# 부르미 확인 타임아웃 시 주문 DB·매칭 메모리 불일치

드리미가 오퍼를 수락한 뒤 부르미가 30초 동안 응답하지 않으면, 매칭 엔진은 재매칭을 시작하지만 주문 DB는 확정 대기 상태에 남는 문제를 기록한다.

> 확인 기준: 2026-08-13, commit `a270828`  
> 상태: **재현 가능한 미해결 결함**

## 요약

드리미의 오퍼 수락은 DB와 인메모리 매칭 상태를 함께 변경한다.

- DB `ORDERS`: `MATCHING` → `PENDING_BOORMI_CONFIRMATION`, `dreami_id` 임시 배정
- 인메모리 `MatchOffer`: `OFFERED` → `PENDING_BOORMI_CONFIRMATION`

하지만 부르미 응답 타임아웃은 인메모리 상태만 되돌린다.

- 인메모리 `MatchOffer`: `PENDING_BOORMI_CONFIRMATION` → `BOORMI_EXPIRED`
- 인메모리 드리미: `PROPOSED` → `MATCHING`
- 인메모리 주문 그룹: `OPEN` → `WAITING`
- DB `ORDERS`: **변경 없음**

따라서 엔진은 주문을 재매칭할 수 있다고 판단하지만, DB는 이미 다른 드리미가 수락한 주문이라고 판단한다. 새 오퍼는 생성되지만 누구도 정상적으로 수락을 완료할 수 없다.

## 정상적으로 기대하는 상태 전이

부르미가 제한 시간 안에 확정하지 않았다면 임시 배정을 해제하고 주문을 다시 매칭 가능한 상태로 만들어야 한다.

```text
ORDERS.order_cd: PENDING_BOORMI_CONFIRMATION → MATCHING
ORDERS.dreami_id: 기존 드리미 UUID → NULL

MatchOffer.status: PENDING_BOORMI_CONFIRMATION → BOORMI_EXPIRED
WaitingDreami.status: PROPOSED → MATCHING
OrderOfferGroup.status: OPEN → WAITING
```

## 현재 실제 상태 전이

```text
드리미 A가 오퍼 수락
  │
  ├─ DB: PENDING_BOORMI_CONFIRMATION + dreami_id=A
  └─ 메모리: 오퍼 PENDING_BOORMI_CONFIRMATION
                 │
                 │ 부르미 30초 미응답
                 ▼
       메모리만 BOORMI_EXPIRED / WAITING으로 복귀
       DB는 PENDING_BOORMI_CONFIRMATION + dreami_id=A 유지
                 │
                 ▼
          새 오퍼가 생성됨
          ├─ 드리미 B 수락: ALREADY_ACCEPTED_BY_OTHER
          └─ 드리미 A 수락: 멱등 재시도로 간주하고 조용히 반환
```

## 코드 근거

### 1. 최초 수락은 DB에 임시 배정을 저장한다

`DreamiService.acceptOffer`는 주문을 비관적 락으로 읽은 뒤 `markPendingBoormiConfirmation`을 호출한다.

```java
order.markPendingBoormiConfirmation(dreamiId);
eventPublisher.publishEvent(new DreamiAcceptedEvent(offerId));
```

`Orders.markPendingBoormiConfirmation`은 두 필드를 함께 변경한다.

```java
public void markPendingBoormiConfirmation(UUID dreamiId) {
    this.dreamiId = dreamiId;
    this.orderCd = OrderCd.PENDING_BOORMI_CONFIRMATION;
}
```

관련 파일:

- `backend/src/main/java/com/naengsam/quick/domain/dreami/service/DreamiService.java`
- `backend/src/main/java/com/naengsam/quick/domain/order/entity/Orders.java`

### 2. 부르미 타임아웃은 DB를 변경하지 않는다

`MatchingService.applyExpireBoormiOffer`는 인메모리 객체만 변경한다. `OrderRepository` 조회, `Orders.rejectDreami()` 호출, DB 복구 이벤트 중 어느 것도 없다.

```java
void applyExpireBoormiOffer(UUID offerId) {
    findOffer(offerId)
            .filter(matchOffer -> matchOffer.status()
                    == MatchOfferStatus.PENDING_BOORMI_CONFIRMATION)
            .ifPresent(matchOffer -> {
                matchOffer.expireByBoormi(LocalDateTime.now(clock));
                boolean released = releaseDreami(matchOffer.dreamiId());
                moveGroupToWaitingIfExhausted(matchOffer.orderId());
                if (released) {
                    matchingBatchDispatcher.markDirty();
                }
            });
}
```

관련 파일:

- `backend/src/main/java/com/naengsam/quick/domain/matching/service/MatchingService.java`

### 3. 다른 드리미의 수락은 DB 상태 때문에 차단된다

재매칭으로 생성된 오퍼를 드리미 B가 수락해도 `DreamiService.acceptOffer`는 DB에 남은 드리미 A를 보고 `ALREADY_ACCEPTED_BY_OTHER`를 발생시킨다.

```java
if (order.getOrderCd() == OrderCd.PENDING_BOORMI_CONFIRMATION) {
    if (dreamiId.equals(order.getDreamiId())) {
        return;
    }
    throw new BusinessException(MatchingErrorCode.ALREADY_ACCEPTED_BY_OTHER);
}
```

드리미 A가 새 오퍼를 다시 수락하는 경우도 복구되지 않는다. 위 코드가 이를 기존 수락의 재시도로 보고 반환하며 `DreamiAcceptedEvent`를 다시 발행하지 않기 때문이다.

## 영향

### 주문

- 매칭 엔진은 계속 새 오퍼를 만들 수 있다.
- 새 드리미는 수락할 때마다 `ALREADY_ACCEPTED_BY_OTHER`를 받는다.
- 기존 드리미의 재수락도 이벤트가 발행되지 않아 부르미 확인 단계로 진행하지 않는다.
- 정상적인 자동 재매칭만으로는 주문을 복구할 수 없다.

### 기존 드리미

DB의 `dreami_id`가 남아 활성 주문으로 집계된다.

```sql
SELECT COUNT(*) FROM ORDERS o
WHERE o.order_cd NOT IN ('COMPLETED','CANCELLED','CLAIM_REVIEW')
  AND (o.boormi_id = :userId OR o.dreami_id = :userId)
```

따라서 해당 드리미가 연결을 끊었다가 다시 온라인 전환하면 `ALREADY_HAS_ACTIVE_ORDER`로 차단될 수 있다. 반면 현재 JVM의 인메모리 상태에서는 이미 `MATCHING`으로 풀려 있으므로, DB와 메모리가 서로 다른 가용 상태를 주장한다.

### 운영상 복구 가능성

데이터가 물리적으로 복구 불가능한 것은 아니다. 부르미가 주문을 직접 취소하거나 별도의 관리·수동 조치로 DB 상태를 고치면 빠져나올 수 있다. 다만 사용자가 아무 조치도 하지 않는 정상 자동 흐름에서는 무기한 고착된다.

## 재현 절차

1. 부르미가 주문을 생성한다.
2. 드리미 A가 오퍼를 수락한다.
3. DB에서 주문이 아래 상태인지 확인한다.

   ```text
   order_cd = PENDING_BOORMI_CONFIRMATION
   dreami_id = A
   ```

4. 부르미가 확인·거절 버튼을 누르지 않고 30초 이상 기다린다.
5. 매칭 엔진이 주문 그룹을 `WAITING`으로 되돌리고 새 오퍼를 생성하는 것을 확인한다.
6. DB를 다시 조회한다. 3번의 값이 그대로 남아 있다.
7. 드리미 B가 새 오퍼를 수락한다.
8. HTTP 409, `MATCH_001` (`ALREADY_ACCEPTED_BY_OTHER`)가 반환되는지 확인한다.
9. 필요하면 드리미 A를 오프라인으로 전환한 뒤 다시 온라인 전환하여 활성 주문 차단도 확인한다.

## 현재 테스트가 발견하지 못하는 이유

관련 단위 테스트는 모두 통과하지만 계층별 상태를 분리해서 검사한다.

| 테스트 영역 | 검증하는 내용 | 빠진 내용 |
| --- | --- | --- |
| `MatchingServiceTest` | 타임아웃 후 오퍼가 `BOORMI_EXPIRED`, 그룹이 `WAITING`, 드리미가 `MATCHING`이 됨 | 같은 시점의 `ORDERS` DB 상태 |
| `DreamiServiceTest` | 첫 수락 시 `PENDING_BOORMI_CONFIRMATION + dreami_id` 저장 | 30초 타임아웃 이후 상태 |
| `DreamiServiceTest` | 다른 드리미가 수락하면 `ALREADY_ACCEPTED_BY_OTHER` | 그 DB 상태가 만료된 오퍼에서 남은 값인지 여부 |

확인 당시 아래 테스트 140개는 모두 성공했다.

```shell
cd backend
./gradlew test \
  --tests 'com.naengsam.quick.domain.matching.service.MatchingServiceTest' \
  --tests 'com.naengsam.quick.domain.dreami.service.DreamiServiceTest' \
  --tests 'com.naengsam.quick.domain.boormi.service.BoormiServiceTest'
```

이 결함을 방지하려면 `드리미 수락 → 부르미 타임아웃 → 재오퍼 → 다른 드리미 수락`을 하나의 시나리오로 검증하는 서비스 통합 테스트가 필요하다.

## 수정 시 지켜야 할 조건

구체적인 구현 방식과 무관하게 다음 불변식이 필요하다.

1. 부르미 타임아웃이 유효하게 처리된 뒤에는 DB와 메모리 양쪽 모두 주문을 재매칭 가능하다고 판단해야 한다.
2. DB 복귀는 `order_cd = PENDING_BOORMI_CONFIRMATION`이며 `dreami_id`가 만료 대상 드리미와 일치할 때만 수행해야 한다.
3. 늦게 도착한 타임아웃이 이미 확정·거절·취소된 주문을 덮어쓰면 안 된다.
4. DB 트랜잭션이 실패하거나 롤백됐는데 인메모리 상태만 먼저 재매칭으로 전환되면 안 된다.
5. 복구 커밋 이후에만 그룹을 `WAITING`으로 돌리고 재매칭 dirty 신호를 발생시켜야 한다.
6. 같은 타임아웃이 중복 실행되어도 결과가 달라지지 않아야 한다.

## 권장 검증 시나리오

- 타임아웃 후 `ORDERS.order_cd == MATCHING`
- 타임아웃 후 `ORDERS.dreami_id == NULL`
- 타임아웃 후 기존 드리미가 다시 온라인 전환 가능
- 타임아웃 후 다른 드리미가 새 오퍼 수락 가능
- 확정 커밋 후 늦은 타임아웃이 `IN_PROGRESS`를 덮어쓰지 않음
- 부르미 거절과 타임아웃이 경합해도 최종 DB·메모리 상태가 일치
- 주문 취소와 타임아웃이 경합해도 `CANCELLED`가 유지됨
- 타임아웃 처리 중 DB 오류가 발생하면 재매칭 오퍼가 발행되지 않음

## 관련 파일

| 파일 | 역할 |
| --- | --- |
| `domain/dreami/service/DreamiService.java` | 최초 수락과 DB 임시 배정 |
| `domain/order/entity/Orders.java` | `PENDING_BOORMI_CONFIRMATION`, `MATCHING` 상태 전이 |
| `domain/order/repository/OrderRepository.java` | 주문 락 조회와 활성 주문 판정 |
| `domain/matching/service/MatchingService.java` | 부르미 타임아웃 및 인메모리 재매칭 |
| `domain/matching/service/MatchingActionScheduler.java` | 30초 타임아웃 예약 |
| `domain/boormi/service/BoormiService.java` | 명시적 거절 시의 정상적인 DB 복귀 구현 |
| `domain/matching/exception/MatchingErrorCode.java` | `ALREADY_ACCEPTED_BY_OTHER` 오류 정의 |

