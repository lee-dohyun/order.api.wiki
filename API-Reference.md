# API 레퍼런스

`src/main/java/com/dh/order/controller/` 기준 전체 엔드포인트 목록입니다.

## 1. 주문 · 결제 · 클레임 (`OrderController`, `/api/orders`)

| 메서드 | 경로 | 권한 / 헤더 | 설명 |
|---|---|---|---|
| `POST` | `/api/orders` | 회원 또는 게스트 (`X-Channel`, `Idempotency-Key`) | 주문 생성 (스냅샷 저장) |
| `POST` | `/api/orders/guest-lookup` | 비회원 (주문번호 + 전화번호) | 비회원 주문 조회 (`guest_token` 반환) |
| `GET` | `/api/orders/mine` | 회원 (`Authorization` / `X-User-*`) | 내 주문 목록 조회 |
| `GET` | `/api/orders/{id}` | 회원 또는 `X-Guest-Token` / 관리자 | 주문 상세 조회 (소유자 불일치 시 404) |
| `POST` | `/api/orders/{id}/pay` | 회원 또는 `X-Guest-Token` | 주문 결제 확정 (Mock + 재고 차감) |
| `GET` | `/api/orders/{id}/shipment` | 회원 / 관리자 | 배송 상태 조회 |
| `POST` | `/api/orders/{id}/claims` | 회원 또는 `X-Guest-Token` (`Idempotency-Key`) | 취소/반품/교환 클레임 신청 |
| `GET` | `/api/orders/{id}/exchange-options` | 회원 또는 `X-Guest-Token` | 교환 가능 옵션 조회 |

---

## 2. 관리자 주문 · 배송 · 클레임 (`OrderController`, `staff` realm)

| 메서드 | 경로 | 설명 |
|---|---|---|
| `GET` | `/api/orders` | 관리자 주문 검색/페이징 (`status`, `from`, `to` 필터) |
| `POST` | `/api/orders/{id}/shipment` | 송장 등록 및 출고 처리 |
| `PUT` | `/api/orders/{id}/shipment/deliver` | 배송 완료 처리 |
| `POST` | `/api/orders/{id}/refund` | 관리자 환불 처리 |
| `GET` | `/api/orders/claims` | 전체 클레임 목록 조회 |
| `POST` | `/api/orders/claims/{claimId}/approve` | 클레임 승인 (부분 환불/재고 복원 또는 교환) |
| `POST` | `/api/orders/claims/{claimId}/reject` | 클레임 반려 |
| `POST` | `/api/orders/claims/{claimId}/exchange-shipment` | 교환 상품 재발송 송장 등록 |

---

## 3. 클러스터 내부 API (`/internal/**`)

| 컨트롤러 | 메서드 | 경로 | 호출 주체 / 설명 |
|---|---|---|---|
| `InternalPurchaseSummaryController` | `GET` | `/internal/purchase-summary` | `auth.api` 전체 회원 확정 구매액 집계 |
| `InternalPurchaseSummaryController` | `GET` | `/internal/purchase-summary/{customerId}` | `auth.api` 단건 회원 확정 구매액 조회 |
| `InternalReviewEligibilityController` | `GET` | `/internal/orders/review-eligibility` | `product.api` 리뷰 작성 가능한 주문 상품 목록 |
| `InternalReviewEligibilityController` | `GET` | `/internal/orders/items/{orderItemId}/review-eligibility` | `product.api` 특정 주문 항목 리뷰 작성 자격 확인 |
