# order.api 위키

`order.api`는 PosSelect 쇼핑몰의 **주문·결제(Mock)·환불·클레임(취소/반품/교환)·배송 도메인 서비스**입니다(Spring Boot `4.0.8` / Java 21 / PostgreSQL `ordersdb`).

## 핵심 역할

- **가격·재고 미보유 원칙**: 주문 시점 상품명·가격·판매자·오퍼 스냅샷(`order_items`)은 `product.api` (`/internal/variants/resolve`, `/internal/offers/resolve`, `/shipping-quote`)에서 확정받아 저장합니다.
- **회원 등급 할인 및 스냅샷**: 주문 생성 시 `auth.api` (`/internal/member-grades/members/{keycloakUserId}`)에서 회원 등급과 할인율을 조회해 `orders` 에 고정합니다.
- **결제 · 클레임 · 재고 보상**: 결제는 현재 Mock 처리(`Payment(..., "MOCK")`)이며, 원격 HTTP 호출과 DB 트랜잭션 분리·멱등성 키·재고 보상 재시도(`inventory_compensations`)·메일 발송 실패 재시도(`notification_failures`)를 관리합니다.

## 페이지

- [아키텍처 · 도메인 모델](Architecture-and-Domain) — 주문/결제/클레임 흐름, 트랜잭션 격리, 재고 보상 및 알림 재시도 구조
- [API 레퍼런스](API-Reference) — 고객/비회원/관리자/내부 API 전체 엔드포인트
- [DB 스키마 · Flyway 마이그레이션](Database-Schema-and-Migrations) — `ordersdb` Flyway `V1`~`V18` 스키마 및 성능 인덱스 요약
- [로컬 개발 · 트러블슈팅](Local-Development-and-Troubleshooting) — Testcontainers 실DB 검증 원칙, 서브에이전트 가드, `verify.sh`, 환경변수
- [재고 차감 트랜잭션 전파 함정](재고-차감-트랜잭션-전파-함정) — `@Transactional(readOnly = true)` 전파 사고 기록 및 현행화

## 관련 링크

- 도메인 표준 용어(주문/배송/결제/환불/재고보상 상태): [gateway Glossary](https://github.com/lee-dohyun/gateway/wiki/Glossary)
