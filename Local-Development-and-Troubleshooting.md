# 로컬 개발 · 트러블슈팅

## 1. 빌드 및 테스트

- **스택**: Java 21, Spring Boot `4.0.8`, Gradle Wrapper (`./gradlew`), PostgreSQL + Testcontainers
- **서브에이전트 가드**: 쓰기 경로/트랜잭션 변경 시 `tx-idempotency-reviewer`, 엔티티/SQL 변경 시 `flyway-migration-guard` 를 사전 점검합니다.

```bash
# Testcontainers 포함 전체 테스트
DOCKER_HOST="unix:///run/user/1000/podman/podman.sock" TESTCONTAINERS_RYUK_DISABLED=true ./gradlew test

# 단일 테스트
./gradlew test --tests com.dh.order.service.OrderServiceTest
```

푸시 전 `scripts/verify.sh` 가 테스트를 자동 검증합니다.

---

## 2. 환경변수 (`application.yml`)

| 환경변수 | 기본값 | 용도 |
|---|---|---|
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | `orders-postgres.customer...:5432/ordersdb` | PostgreSQL 연결 |
| `STAFF_REALM_URL` | `http://keycloak-service.keycloak.svc.cluster.local/realms/staff` | 관리자(`staff` realm) JWT 검증 |
| `BASE_CURRENCY` | `KRW` | 주문 금액 저장 기본 통화 |
| `INVENTORY_COMPENSATION_*` | `poll:60s`, `watch:5m`, `retry:1m~1h` | 재고 보상 폴링/타임아웃/재시도 주기 |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM` | `smtp.gmail.com:587` | 주문/배송/환불 메일 발송 |

---

## 3. 정합성 및 트러블슈팅 원칙

1. **트랜잭션 전파 · 멱등성 검증은 실 DB 실측 필수**: Mockito 단위 테스트는 트랜잭션 flush/전파 경계를 잡지 못합니다. 쓰기 경로 수정 시 동일 `Idempotency-Key` 2회 호출로 1회만 반영되는지 실제 DB에서 확인하고 테스트 데이터를 원복해야 합니다.
2. **소유자 불일치 응답은 `404`**: 순번 `BIGSERIAL` ID 추측 공격을 막기 위해 타인 주문 조회·변경 시 `403` 이 아니라 `404` 를 반환합니다.
3. **Resilience4j `ignoreExceptions`**: `OutOfStockException` / `ExchangeOutOfStockException` 을 실패율에 합산하면 품절 시도 몇 번으로 전체 결제 서킷이 열리므로 예외 무시 목록을 유지해야 합니다.
4. **Jackson 2 / 3 공존**: Boot 4 웹 계층은 Jackson 3를 사용하지만 `ProductApiClient` 와 `AuthApiClient` 는 기존 응답 파싱 호환을 위해 `spring-boot-jackson2` 빈을 유지합니다.
