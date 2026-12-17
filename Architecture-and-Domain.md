# 아키텍처 · 도메인 모델

주문·결제·환불·클레임 상태값과 재고 보상 상태의 단일 기준은 [gateway Glossary](https://github.com/lee-dohyun/gateway/wiki/Glossary) 를 따릅니다.

## 1. 주문 · 결제 · 재고 보상 흐름

```mermaid
sequenceDiagram
    participant Client as 브라우저 (product/customer.front)
    participant Order as order.api
    participant Auth as auth.api (/internal)
    participant Prod as product.api (/internal)
    participant DB as PostgreSQL (ordersdb)

    Client->>Order: POST /api/orders (Idempotency-Key)
    Note over Order: NOT_SUPPORTED (원격 호출 전 로컬 TX 없음)
    Order->>Auth: GET /internal/member-grades/members/{sub}
    Order->>Prod: POST /internal/offers/shipping-quote & resolve
    Order->>DB: orders / order_items 스냅샷 커밋

    Client->>Order: POST /api/orders/{id}/pay
    Note over Order: NOT_SUPPORTED -> 원격 재고 차감과 TX 분리
    Order->>Prod: POST /internal/inventory/deduct
    Order->>DB: 결제 확정 (MOCK) + orders 상태 갱신
    Order->>Auth: POST /internal/notifications (ORDER_PAID)
```

- **원격 호출과 `@Transactional` 분리**: `OrderService.createOrder` 와 `payOrder` 는 `@Transactional(propagation = Propagation.NOT_SUPPORTED)` 로 실행되어, 원격 HTTP 호출(`ProductApiClient`, `AuthApiClient`) 중 타임아웃이 발생해도 로컬 DB 커넥션을 점유하거나 무의미한 롤백에 얽히지 않습니다.
- **멱등성 키 (`Idempotency-Key`)**: `orders` (`uq_orders_idempotency_key`)와 `order_claims` (`uq_order_claims_idempotency_key`) 모두 요청 해시(`idempotency_request_hash`)를 포함한 중복 방지 인덱스를 유지합니다.
- **재고 보상 재시도 (`inventory_compensations`)**: 결제 중간 실패·보상 필요 시 보상 레코드를 적재하고 `app.inventory-compensation.*` 설정(`poll-interval: 60s`, `watch-timeout: 5m`, `retry-delay: 1m` ~ `max-retry-delay: 1h`)으로 백그라운드 재시도합니다.
- **Resilience4j 서킷브레이커**: `productApi` 서킷브레이커는 `OutOfStockException` 과 `ExchangeOutOfStockException` 을 `ignoreExceptions` 로 지정해 품절 응답이 회로를 열지 않도록 차단합니다.

---

## 2. 클레임 (취소 · 반품 · 교환) · 배송 · 알림

1. **클레임 (`ClaimService`, `ClaimCommitter`)**:
   - 주문 유형 `CANCEL`, `RETURN`, `EXCHANGE` 지원(`V12`, `V13`).
   - 부분 클레임 시 `order_items.claimed_quantity` 와 `orders.returned_item_amount` 를 갱신하며, 교환 승인 시 `exchange_variant_id` 재고 차감 및 교환 운송장(`exchange_carrier`, `exchange_tracking_number`)을 관리합니다.
   - `ClaimCommitter` 는 `@Transactional` 경계를 전담합니다.
2. **비회원 주문 조회**: 주문 생성 시 `guest_token` (UUID)과 `guest_email` 을 저장하고, `POST /api/orders/guest-lookup` 또는 `X-Guest-Token` 헤더로 단건 조회·클레임 신청을 허용합니다.
3. **다국어 고객 메일 및 실패 재시도 (`OrderNotificationService`, `notification_failures`)**:
   - `orders.customer_locale` (`V18`)에 주문 생성 시점의 고객 로케일(`ko`/`en`/`zh`/`ja`)을 스냅샷으로 저장합니다.
   - 결제 완료(`notifyPaid`), 출고(`notifyShipped`), 배송 완료(`notifyDelivered`), 환불(`notifyRefunded`), 클레임 환불(`notifyClaimRefunded`) 메일을 발송하며, 실패 시 `notification_failures` 테이블에 기록합니다.
4. **내부 연동 제공**:
   - `auth.api` 등급 재계산용 구매 요약(`/internal/purchase-summary`)
   - `product.api` 리뷰 작성 자격 검증(`/internal/orders/review-eligibility`, `/items/{orderItemId}/review-eligibility`)
