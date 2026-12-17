# DB 스키마 · Flyway 마이그레이션

`order.api`는 PostgreSQL `ordersdb` 를 사용하며 `ddl-auto: validate` + `flyway.enabled: true` 로 운영됩니다.

## 마이그레이션 이력 (`V1` ~ `V18`)

| 버전 | 파일명 | 주요 변경 내용 |
|---|---|---|
| `V1` | `V1__baseline.sql` | `orders`, `order_items`, `shipments` 기본 테이블 |
| `V2` | `V2__widen_orders_status_check.sql` | `orders_status_check` 제약 확장 |
| `V3` | `V3__payments_and_refunds.sql` | `payments`, `refunds` 테이블 생성 |
| `V4` | `V4__orders_owner_key.sql` | `orders.customer_id` (`sub`), `guest_token` 및 `idx_orders_customer_id` |
| `V5` | `V5__add_channels.sql` | `channels` 테이블 및 `orders.channel_id` 외래키 |
| `V6` | `V6__order_items_seller_snapshot.sql` | `order_items.seller_id`, `seller_name` 스냅샷 컬럼 |
| `V7` | `V7__order_items_offer_id.sql` | `order_items.offer_id` 추가 및 `seller_name` 길이 확장(`VARCHAR(200)`) |
| `V8` | `V8__inventory_compensations.sql` | `inventory_compensations` 보상 큐 테이블 및 미종결 인덱스 |
| `V9` | `V9__orders_grade_discount.sql` | `discount_amount`, `grade_code`, `grade_discount_rate` 및 음수 방지 CHECK |
| `V10` | `V10__orders_idempotency_key.sql` | `orders.idempotency_key`, `idempotency_request_hash`, 부분 유니크 인덱스 |
| `V11` | `V11__orders_shipping_fee.sql` | `orders.shipping_fee` 및 음수 방지 CHECK |
| `V12` | `V12__order_claims.sql` | `order_claims`, `order_claim_items`, `order_items.claimed_quantity`, `orders.returned_item_amount`, `inventory_compensations.claim_id` |
| `V13` | `V13__order_claims_exchange.sql` | `EXCHANGE` 클레임 유형·상태 확장, 교환 송장/교환 변형 컬럼 |
| `V14` | `V14__orders_guest_email.sql` | `orders.guest_email` 추가 |
| `V15` | `V15__notification_failures.sql` | `notification_failures` 발송 실패 이력 테이블 |
| `V16` | `V16__admin_audit_logs.sql` | `admin_audit_logs` 관리자 감사 로그 테이블 |
| `V17` | `V17__add_order_performance_indexes.sql` | `idx_order_items_order_id`, `idx_orders_status_created`, `idx_orders_customer_created`, `idx_orders_legacy_email` |
| `V18` | `V18__orders_customer_locale.sql` | `orders.customer_locale` 고객 로케일 스냅샷(기본 `'ko'`) |

## 스키마 변경 주의사항
- `V*__*.sql` 기배포 파일 수정 금지, push 직전 `origin/main` 의 마이그레이션 최신 번호 확인 필수.
- enum 값 확장 시 PostgreSQL 기존 `CHECK` 제약을 `DROP CONSTRAINT` + `ADD CONSTRAINT` 로 함께 넓혀야 합니다(`V2`, `V13` 참고).
