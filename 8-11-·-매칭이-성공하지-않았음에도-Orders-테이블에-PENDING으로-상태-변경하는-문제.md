### 1. 문제

`DreamiService.acceptOffer()`가 **주문 상태를 확인하지 않고 무조건 씀**.

```java
Orders order = orderRepository.findById(orderId)...
order.markPendingBoormiConfirmation();   // MATCHING인지 확인 없이 무조건 PENDING 전이
```

- `isDreamiOfferOwner`는 "내 오퍼인가"만 확인, 오퍼가 아직 살아있는지(OFFERED 여부)는 미확인
- 선착순에서 진 드리미도 수락 버튼을 누르는데 성공하고  이 검사를 통과 → DB 먼저 쓰고 커밋 후 매칭 엔진에 제출 → "마감됨"을 뒤늦게 들음 → 되돌리는 로직 없음
- 추가로 `Orders`에 `@Version`/`@DynamicUpdate` 부재 → dirty checking이 전체 컬럼 UPDATE 발생 → 늦게 커밋되는(패배한) 트랜잭션이 자기 트랜잭션 시작 시점의 낡은 스냅샷(예: `dreami_id=null`)까지 같이 덮어씀

### 2. 원인으로 발생한 문제

- 200건 중 4건(≈1%)에서, `ORDERS`가 이미 `IN_PROGRESS` 확정된 뒤 나중에 커밋된 패배자 트랜잭션이 `order_cd`를 `PENDING`으로, `dreami_id`를 `null`로 되돌림(전체 컬럼 덮어쓰기) → `DELIVERY`는 이미 생성돼 살아있는데 `ORDERS`만 되감겨 두 테이블 불일치
- 그중 1건은 되감기가 배달 시작 트랜잭션보다 먼저 발생 → 엔진이 주문 재조회 시 `IN_PROGRESS`가 아니라고 판단 → 배달 자체가 미시작(실제 서비스 장애)
- 나머지는 SSE `delivery_started` 알림 유실로 이어짐 — 별개 버그 아니고 이 문제의 하위 증상

### 3. 해결책과 장단점
#### ① if 조건문 가드
- 장점: 구현 간단
- 단점: 확인·쓰기 사이 시간차 존재 → 진짜 동시 통과 케이스 차단 불가, 근본 해결 아님

#### ② 낙관적 락(`@Version`)
- 장점: JPA 표준, 엔티티 방식 유지 가능
- 단점: 스키마 컬럼 추가 필요, 충돌이 커밋(flush) 시점에야 예외로 발현 → 예외 변환 로직 별도 필요, AFTER_COMMIT 이벤트 구조와 맞물려 복잡도 증가

#### ③ 비관적 락
- 장점: 확실한 순차 처리, 이해가 쉬움
- 단점: 락 대기 행렬 발생, 다수 드리미 경합 시 손해 증가

#### ④ `@DynamicUpdate`
- 장점: 낡은 스냅샷으로 인한 타 컬럼 덮어쓰기 방지
- 단점: ③ 채택 시 dirty-checking 자체가 발생 안 하므로 불필요

#### ⑤ 조건부 UPDATE**(`WHERE order_cd='MATCHING'`)
- 장점: 확인+쓰기 완전 원자적, 스키마 변경 불필요, 영향행 0/1로 결과 즉시 판단, 기존 네이티브 쿼리 관행과 일치
- 단점: 엔티티 미경유로 같은 트랜잭션 내 캐시된 엔티티 있을 시 stale 위험(`clearAutomatically`로 방어 가능, 현재 메서드는 캐시 자체가 없어 해당 없음), clearAutomatically로 방어한다고 해도 의도치 않은 detach문제 발생 가능

### 단순히 락을 사용한다면
#### 시나리오(락만 걸고 무조건 씀):
A: 락 획득 → 값 수정(PENDING) → 락 해제(커밋)
B: (A 끝날 때까지 대기) → 락 획득 → 값 수정(PENDING) → 락 해제(커밋) ← 그대로 덮어씀
이러면 순서만 강제될 뿐, B가 여전히 무조건 쓰기 때문에 문제가 안 풀림. 락은 동시에 못 들어오게 막을 뿐이지 들어온 다음에 뭘 할지는 코드가 판단해야 함

#### 락 방식을 쓰려면
A: 락 획득(FOR UPDATE로 조회) → 상태 확인(MATCHING 맞음) → PENDING으로 수정 → 락 해제(커밋)
B: (A 끝날 때까지 대기) → 락 획득(FOR UPDATE로 조회) → 상태 확인(이 시점에 다시 읽으면 A가 이미 바꿔놔서 PENDING/IN_PROGRESS로 보임) →
   → "MATCHING 아님" 판정 → 쓰지 않고 ALREADY_ACCEPTED_BY_OTHER 예외


### 4. 최종 선택

- ① if 조건문 가드만
  - 확인(check)과 쓰기(write) 사이에 시간차가 남아있어서, 두 트랜잭션이 "동시에" MATCHING을 보고 둘 다 통과하는 진짜 동시성 케이스를 못 막음. 근본 해결이 아님.

- ② 낙관적 락(`@Version`)
  - 스키마에 컬럼 추가 필요. 충돌이 **커밋(flush) 시점**에야 예외로 터져서 `OptimisticLockException`을 잡아 비즈니스 예외로 바꾸는 처리가 별도로 필요. 지금 구조(수락 즉시 커밋 후 AFTER_COMMIT 이벤트 발행)와 맞물려 복잡도만 늘어남.

- ③ 조건부 UPDATE(원자적 네이티브 쿼리
  - 원자성 자체는 확실하고 스키마 변경도 없음. 근데 이건 영속성 컨텍스트를 **우회**하는 방식이라, `markConsumedIfIssued`의 `clearAutomatically=true`가 같은 트랜잭션의 `delivery` 엔티티를 detach시켜 상태 변경이 조용히 유실된 사건과 같은 계열의 위험을 코드에 남김. 지금 당장은 `acceptOffer`가 다른 엔티티를 안 건드리니 안전하지만, **나중에 이 메서드에 로직이 추가되면 재발할 수 있는 "숨은 전제조건"**이라는 게 문제

- ④ `@DynamicUpdate`** — 탈락(불필요)
  - "낡은 스냅샷이 다른 컬럼까지 덮어쓰는" 증상만 완화하는 대증요법. ③이나 ⑤를 쓰면 애초에 전체 컬럼 dirty-checking UPDATE 자체가 안 일어나거나(③) 락 안에서 최신값을 재확인하므로(⑤) 이 문제가 자동으로 해소돼서 따로 쓸 이유가 없어짐.

- **⑤ 비관적 락(`@Lock(PESSIMISTIC_WRITE)`)** → 채택

1. **영속성 컨텍스트를 우회하지 않음**: 엔티티를 정상적으로 로드하고, 정상적인 dirty-checking으로 flush함. ③이 가진 "미래에 재발할 수 있는 stale-read 지뢰"가 구조적으로 존재하지 않음.
2. **이미 이 코드베이스에 검증된 패턴**: `DreamiRepository.findByDreamiId`가 같은 목적(check-then-act 직렬화)으로 이미 이 방식을 씀. 새로운 개념 도입이 아니라 기존 컨벤션 재사용.
3. **스키마 변경 불필요**: ②와 달리 컬럼 추가 없음.
4. **락 대기 비용이 이 시나리오에선 무시할 수준**: 실제 동시성 규모(한 주문에 최대 3명, `MAX_OFFER_COUNT`)와 임계구역 길이(상태 하나 바꾸는 짧은 트랜잭션)를 따져보면 대기시간은 길어야 수십~수백 밀리초. 30초 TTL과는 비교가 안 되는 수준
5. **가독성** — check-then-act가 자바 코드에 그대로 드러남(`if (order.getOrderCd() != MATCHING) throw ...`). SQL WHERE절 안에 암묵적으로 숨어있는 ③보다 다음 사람이 읽고 이해하기 쉬움.