## 고민 배경

쉼,부름에서는 배달원(드리미)이 물건을 픽업하면 배달 상태를 서버 내부에서 `픽업중(PICKUP_NORMAL)`에서 `물품 배송중(DELIVERING)`으로 변경합니다.

<br>

정상적인 흐름이라면 다음과 같습니다.

```
배달원(드리미)이 픽업 완료
        ↓
픽업 인증 사진 확인
        ↓
배달 상태를 물품 배송중(DELIVERING)으로 변경
        ↓
DB에도 변경된 상태 저장
```

그런데 실제로는 이상한 문제가 발생했습니다.

<br>

**픽업 완료 요청**을 보내면 서버는 **성공 응답**을 반환했고,
응답에 포함된 배달 상태 역시 `물품 배송중(DELIVERING)`으로 정상적으로 표시됐습니다.

<br>

하지만 계속 픽업 인증 사진을 업로드하고 픽업 완료 요청을 했음에도 진행할 수 없다는 문구만 나오고
다음 단계로 넘어가지지 않았습니다.

그래서 DB를 직접 확인해보니, 배달 상태는 여전히 `픽업중(PICKUP_NORMAL)`이었습니다.

```
API 응답    : 물품 배송중(DELIVERING)
DB 실제 상태 : 픽업중(PICKUP_NORMAL)
```

즉, 애플리케이션 안에서는 상태가 변경된 것처럼 보이지만 **실제 DB**에는 변경 내용이 저장되지 않는 문제였습니다.

<br>

같은 방식으로 구현된 배달 완료 처리에서도, 사용자는 전달이 완료 되었다고 알림이 오지만
정작 `전달완료(DELIVERED)` 상태가 DB에 저장되지 않는 동일한 문제가 발생했습니다

---

## 문제 발생 이유

### 1. 배달 상태는 별도의 저장 코드 없이 변경하고 있었습니다

쉼,부름에서는 먼저 DB에서 배달 정보를 조회한 뒤, 조회한 객체의 상태를 변경합니다.

흐름을 단순화하면 다음과 같습니다.

```
DB에서 배달 정보 조회
        ↓
배달 객체의 상태 변경
        ↓
트랜잭션 종료
        ↓
JPA가 변경 사실을 확인하고 자동으로 UPDATE 실행 (Dirty Check)
```

여기에서는 상태를 변경한 뒤 별도로 `save()`를 호출하지 않습니다.
대신 JPA의 변경 감지 기능을 이용하고 있습니다 (@Transactional + Dirty Check)

이를 간단하게 Java 수도코드로 표현하면 아래와 같습니다.

```java
class OrderService {

    @Transactional // 1. 트랜잭션 시작 & 영속성 컨텍스트 활성화
    function updateOrderStatus(orderId, newStatus) {
        // 2. 조회: 엔티티를 영속성 컨텍스트(1차 캐시)에 로드 + 최초 상태 '스냅샷' 기록
        Order order = orderRepository.findById(orderId);

        // 3. 엔티티 상태 변경 (메모리 상의 자바 객체 필드만 수정)
        order.changeStatus(newStatus);

        // 별도의 orderRepository.save(order) 호출 생략!
    } 
}
```

<br>

JPA가 관리하고 있는 객체의 값이 변경되면 트랜잭션이 끝날 때 변경된 값을 확인한 뒤 필요한 `UPDATE` 쿼리를 실행합니다.

<br>

예를 들어 DB에서 다음과 같은 배달 정보를 조회했다고 하겠습니다.

```
delivery
status = 픽업중(PICKUP_NORMAL)
```

이 객체가 JPA의 관리 대상인 상태에서 값을 다음과 같이 변경하면,

```
status = 물품 배송중(DELIVERING)
```

트랜잭션 종료 시 JPA가 변경 사실을 발견해 DB에도 `물품 배송중(DELIVERING)` 상태를 저장합니다.

문제는 **픽업 인증 사진을 확인하는 과정**에서 이 배달 객체가 JPA의 관리 대상에서 빠져버리고 있었다는 점이었습니다.

> 처음 구현 단계에서는 문제가 없었지만, 픽업 인증 사진 처리 과정을 수정하고나서 이 문제가 발생했습니다
> 

<br>

---

### 2. 픽업 인증 사진을 확인하면서 업로드 세션을 소비합니다

(업로드 세션에 대한 내용은 [링크](https://github.com/softeerbootcamp-8th/WEB-Team3-NaengSam/wiki/UploadSession-%E2%80%90-%EC%98%9B-%ED%82%A4-%EC%9E%AC%EC%82%AC%EC%9A%A9-%EA%B3%B5%EA%B2%A9-%EB%B0%A9%EC%96%B4-%EC%84%A4%EA%B3%84)를 참고해주세요)

배달원(드리미)이 픽업을 완료하려면 먼저 픽업 인증 사진이 정상적으로 업로드됐는지 확인해야 합니다.

인증 사진은 한 번 사용한 뒤 다시 사용할 수 없도록 업로드 세션의 상태를 다음과 같이 변경합니다.

```
ISSUED → CONSUMED
```

이때 쉼,부름에서는 먼저 업로드 세션을 조회하고 수정하는 방식이 아니라,
JPQL을 이용해서 다음과 같은 조건부 UPDATE를 사용하고 있었습니다.

```java
@Modifying(clearAutomatically = true)
@Query("""
        UPDATE UploadSession s
        SET s.status = com.naengsam.quick.domain.upload.entity.UploadSessionCd.CONSUMED,
            s.consumedDtm = CURRENT_TIMESTAMP
        WHERE s.s3Key = :s3Key
          AND s.status = com.naengsam.quick.domain.upload.entity.UploadSessionCd.ISSUED
        """)
int markConsumedIfIssued(@Param("s3Key") String s3Key);
```

이 방식은 현재 상태가 `ISSUED`인 경우에만 `CONSUMED`로 변경합니다.

<br>

따라서 다음 두 작업을 하나의 SQL로 처리할 수 있습니다.

```
아직 사용하지 않은 세션인지 확인
+
사용한 세션으로 상태 변경
```

UPDATE 결과가 1건이면 정상적으로 소비된 것이고, 0건이면 이미 사용됐거나 존재하지 않는 세션이라고 판단할 수 있습니다.

<br>

### 그러면 조건부 UPDATE를 왜 사용 했을까?

이 방식은 같은 인증 사진을 동시에 여러 요청에서 사용하려는 상황에서도 유리합니다.

예를 들어 두 요청이 거의 동시에 다음 작업을 시도한다고 하겠습니다.

```
요청 A : ISSUED → CONSUMED 시도
요청 B : ISSUED → CONSUMED 시도
```

먼저 처리된 요청만 조건을 만족해 1건을 수정할 수 있습니다.

그 이후 요청은 이미 상태가 `CONSUMED`이므로 수정되는 행이 없습니다.

따라서 별도의 복잡한 조회와 상태 변경 과정 없이 DB에서 원자적으로 상태를 변경할 수 있다는 장점이 있습니다.

이 때문에 조건부 UPDATE 방식 자체는 그대로 유지할 필요가 있었습니다.

<br>

---

### 3. 문제는 조건부 UPDATE가 아니라 `clearAutomatically = true`였습니다

업로드 세션을 변경하는 쿼리에는 다음 설정이 붙어 있었습니다.

```java
@Modifying(clearAutomatically = true)
```

`@Modifying`을 이용한 JPQL UPDATE는 일반적인 엔티티 수정 방식과 동작이 다릅니다.

일반적인 방식은 다음과 같습니다.

```
DB
 ↓
JPA가 객체를 관리
 ↓
객체 값 변경
 ↓
JPA가 변경을 감지
 ↓
DB UPDATE
```

반면 벌크 UPDATE는 중간의 객체 관리 과정을 거치지 않고 DB를 바로 수정합니다.

```
JPA가 관리 중인 객체
        │
        │ 거치지 않음
        ▼
DB 직접 UPDATE
```

이 때문에 DB는 변경됐는데 JPA가 이미 가지고 있던 객체에는 이전 값이 남아 있을 수 있습니다.

이런 오래된 값을 다시 사용하는 문제를 방지하기 위해 `clearAutomatically = true`를 사용하고 있었습니다.

벌크 UPDATE가 끝나면 JPA가 관리하고 있던 객체들을 제거하고, 이후 다시 조회할 때 DB에서 최신 값을 읽도록 하는 방식입니다.

<br>

---

### 4. 하지만 `clearAutomatically`는 업로드 세션만 제거하지 않는다

여기서 문제가 발생했습니다.

`clearAutomatically = true`는 방금 수정한 업로드 세션만 JPA의 관리 대상에서 제거하는 것이 아니였습니다.

현재 트랜잭션에서 JPA가 관리하고 있던 객체 전체를 관리 대상에서 제거합니다.

픽업 완료 흐름에서는 이미 그 전에 배달 정보를 조회한 상태였습니다.

따라서 실제 흐름은 다음과 같았습니다.

```
1. 배달 정보 조회

   delivery = 픽업중(PICKUP_NORMAL)

   JPA 관리 대상
   └─ delivery

2. 픽업 인증 사진 확인

   업로드 세션을 CONSUMED로 UPDATE
   ↓
   clearAutomatically 실행
   ↓
   JPA가 관리 중인 객체 전체 제거

3. 결과

   delivery 객체는 메모리에는 존재
   하지만 더 이상 JPA가 관리하지 않음

4. 배달 상태 변경

   픽업중(PICKUP_NORMAL) → 물품 배송중(DELIVERING)

   메모리의 객체 값은 정상적으로 변경

5. 트랜잭션 종료

   JPA 관리 대상에 delivery가 없음
   ↓
   변경 사실을 확인하지 못함
   ↓
   DB UPDATE가 실행되지 않음
```

이를 그림으로 확인하면 아래와 같습니다.

```mermaid
sequenceDiagram
    autonumber
    actor Service as 비즈니스 로직
    participant PC as 영속성 컨텍스트(1차 캐시)
    participant DB as 데이터베이스

    Note over Service, DB: 1. 배달 정보 조회
    Service->>DB: delivery 조회
    DB-->>PC: Entity 로드
    PC-->>Service: delivery 반환 (영속 상태: PICKUP_NORMAL)

    Note over Service, DB: 2. 벌크 연산 & 캐시 클리어
    Service->>DB: 세션 UPDATE (CONSUMED)
    Note over PC: clearAutomatically 실행<br/>(1차 캐시 초기화)

    Note over Service, DB: 3 & 4. 준영속 객체 수정
    Note over Service: delivery는 준영속 상태(Detached)<br/>상태값만 변경 (DELIVERING)

    Note over Service, DB: 5. 트랜잭션 커밋
    Service->>PC: 트랜잭션 종료 (Flush 시도)
    Note over PC: 1차 캐시가 비어있어<br/>변경 감지(Dirty Checking) 불가
    Note over DB: ❌ UPDATE 쿼리 발생하지 않음
```

핵심은 `delivery` 객체 자체가 사라진 것은 아니라는 점입니다.

<br>

자바 객체는 그대로 남아 있기 때문에 다음 상태 변경도 정상적으로 실행됩니다.

```
픽업중(PICKUP_NORMAL) → 물품 배송중(DELIVERING)
```

따라서 이 객체를 기반으로 응답을 만들면 API에서는 `물품 배송중(DELIVERING)` 상태가 반환됩니다.

하지만 JPA는 이미 해당 객체를 관리하지 않고 있기 때문에 DB에는 아무런 UPDATE도 실행하지 않습니다.

이 때문에 다음과 같은 이상한 결과가 만들어졌습니다.

```
메모리의 delivery : 물품 배송중(DELIVERING)
DB의 delivery     : 픽업중(PICKUP_NORMAL)
```

즉, API는 성공한 것처럼 보이지만 실제 데이터는 변경되지 않는 상황이었습니다.
(Java 객체의 멤버만 값이 수정 되고, 이를 JPA가 자동으로 DB에 반영해주지 못하는 상태)

<br>

---

### 5. 호출 순서만 변경하는 것으로는 해결되지 않는다

처음에는 다음과 같이 순서를 조정하는 방법도 생각할 수 있습니다.

```
인증 사진 확인
        ↓
배달 상태 변경
```

하지만 실제 구조에서는 배달 정보를 그보다 앞에서 이미 조회하고 있었습니다.

전체 흐름은 다음과 같습니다.

```
배달 정보 조회
        ↓
인증 사진 확인
        ↓
배달 상태 변경
```

따라서 인증 사진 확인 과정에서 영속성 컨텍스트가 초기화되면 이미 조회한 배달 객체는 그대로 관리 대상에서 빠집니다.

즉, 상태 변경 코드의 위치만 바꾸는 것으로는 근본적으로 해결할 수 없었습니다.

관리 대상에서 빠진 객체를 다시 DB에서 조회하거나 다시 관리 대상에 포함시키는 방법도 있지만, 현재 문제에서는 더 단순한 해결책이 있었습니다.

<br>

---

### 6. `clearAutomatically`가 정말 필요한지 다시 확인

`clearAutomatically = true`를 사용한 원래 목적은 벌크 UPDATE 이후 오래된 업로드 세션 정보를 다시 읽는 상황을 방지하기 위해서였고, 일반적인 상황에서는 붙이는게 관례입니다.

하지만 원인이 이 clearAutomatically였으니, 실제 업로드 세션 소비 흐름을 다시 확인했습니다.

동작은 다음과 같습니다.

```
업로드 세션을 CONSUMED로 변경 시도
        ↓
수정된 행이 1개인가?
        ├─ 예 → 성공 반환
        │
        └─ 아니오 → 해당 키가 존재하는지만 확인 후 실패 반환
```

성공한 경우에는 UPDATE 결과가 1건인지 확인한 뒤 바로 종료합니다.

```
UPDATE 성공
→ 1 반환
→ 성공 처리
```

업로드 세션을 다시 조회해 `status == CONSUMED`인지 검사하지 않습니다.

따라서 JPA 안에 이전 `ISSUED` 상태의 객체가 남아 있다고 해도 이 값을 다시 사용하는 코드가 없습니다.

실패한 경우에도 DB에 해당 키가 존재하는지 확인하기 위한 조회만 수행하며, 조회한 상태값을 기반으로 추가 상태 전이를 수행하지 않습니다.

즉, 현재 흐름에서는 `clearAutomatically`가 방지하려던 문제가 실제로 발생하지 않는 구조였습니다.

<br>

---

### 7. 각 방법을 비교

#### `clearAutomatically = true` 유지

clearAutomatically의 장점은 벌크 UPDATE 이후 JPA가 오래된 객체를 다시 사용하는 문제를 방지할 수 있다는 점입니다.

하지만 현재처럼 다른 도메인의 처리 과정에서 호출되면 배달 객체까지 관리 대상에서 제거됩니다.

```
업로드 세션 UPDATE
        ↓
영속성 컨텍스트 전체 초기화
        ↓
배달 객체까지 관리 대상에서 제거
```

결국 업로드 세션을 보호하기 위한 설정이 배달 상태 변경을 방해하게 됩니다.

<br>

#### 배달 정보를 다시 조회

업로드 세션을 처리한 이후 배달 정보를 DB에서 다시 조회하면 다시 JPA의 관리 대상으로 만들 수 있습니다.

```
배달 정보 조회
        ↓
업로드 세션 처리
        ↓
배달 정보 다시 조회
        ↓
상태 변경
```

Java 수도 코드로 예를 들면

```java
@Service
@Transactional
public class MemberService {

    public void updateAndProcess(Long memberId) {
        Member member = memberRepository.findById(memberId).orElseThrow();
				
				// !! 이 과정 내부에서 clearAutomatically를 쓴다고 가정
        memberRepository.updateStatus(memberId, "ACTIVE");
				
				// 다시 재조회!!
        Member updatedMember = memberRepository.findById(memberId).orElseThrow();
			  // 다른 비즈니스 로직 수행
    }
}
```

이런식으로 구현 해야합니다.

<br>

하지만 이 방법은 기존 설정을 유지할 수 있다는 장점은 있지만, 영속성 컨텍스트 전체를 초기화한 뒤 필요한 데이터를 다시 조회해야 하는 코드가 추가됩니다.

<br>

#### `clearAutomatically = true` 제거

조건부 UPDATE 자체는 그대로 유지하고, 자동 초기화만 제거하는 방법입니다.

```java
@Modifying
@Query("""
        UPDATE UploadSession s
        SET s.status = ...CONSUMED,
            s.consumedDtm = CURRENT_TIMESTAMP
        WHERE s.s3Key = :s3Key
          AND s.status = ...ISSUED
        """)
int markConsumedIfIssued(@Param("s3Key") String s3Key);
```

업로드 세션 소비 과정에서는 벌크 UPDATE 이후 해당 객체의 최신 상태를 다시 읽어 사용하는 흐름이 없기 때문에 기존 동작에는 영향을 주지 않습니다.

반면 영속성 컨텍스트 전체가 초기화되지 않으므로 기존에 조회했던 배달 객체도 계속 JPA의 관리 대상으로 유지됩니다.

```
배달 정보 조회
        ↓
업로드 세션 CONSUMED 처리
        ↓
배달 객체는 계속 JPA 관리 상태 유지
        ↓
배달 상태를 물품 배송중(DELIVERING)으로 변경
        ↓
트랜잭션 종료
        ↓
JPA가 상태 변경을 감지
        ↓
DB UPDATE
```

현재 구조에서는 가장 단순하게 문제의 원인을 제거할 수 있는 방법이었습니다.

---

## 최종 결정

업로드 세션을 소비하는 조건부 UPDATE에서 `clearAutomatically = true`를 제거하기로 결정했습니다.

```java
@Modifying
@Query("""
        UPDATE UploadSession s
        SET s.status = ...CONSUMED,
            s.consumedDtm = CURRENT_TIMESTAMP
        WHERE s.s3Key = :s3Key
          AND s.status = ...ISSUED
        """)
int markConsumedIfIssued(@Param("s3Key") String s3Key);
```

조건부 UPDATE를 사용한 이유였던 동시성 제어는 그대로 유지합니다.

대신 현재 코드에서 필요하지 않은 영속성 컨텍스트 전체 초기화를 제거해 다른 도메인의 객체가 의도치 않게 관리 대상에서 빠지는 문제를 막습니다.

<br>

---

### 배운 점

이번 문제의 핵심은 `clearAutomatically = true`가 특정 엔티티만 정리하는 옵션이 아니라 현재 영속성 컨텍스트 전체에 영향을 준다는 점이었습니다.

특히 이 서비스처럼 하나의 작업에서 배달, 업로드 등 여러 도메인의 로직을 함께 처리하는 경우 한쪽에서 영속성 컨텍스트를 초기화하면 다른 쪽에서 변경 중이던 객체까지 영향을 받을 수 있습니다.

따라서 벌크 UPDATE에 `clearAutomatically = true`를 관례적으로 추가하기보다, 벌크 UPDATE 이후 실제로 오래된 엔티티를 다시 사용하는 흐름이 있는지 확인한 뒤 필요한 경우에만 사용하는 것이 적절하다고 판단했습니다.