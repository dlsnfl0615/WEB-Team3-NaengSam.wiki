
## 1. 막으려는 공격 시나리오

Presigned URL 기반 업로드에서, 업로드 완료를 검증하는 API가 "클라이언트가 보낸 key에 대해 S3에 파일이 존재하는가"만으로 판단한다고 가정합니다. 이 key가 애초에 이 요청을 위해 발급된 것인지는 따지지 않고, 클라이언트가 제출한 값을 그대로 믿고 S3에 물어보는 것입니다.

1. 공격자가 과거에 `abc` 키로 **민증 사진**을 업로드해 둡니다. (S3에 `abc` 객체 존재)
2. 이후 서버가 **픽업 완료 사진**을 받기 위해 새 업로드 키 `def`를 발급합니다.
3. 공격자는 `def`에는 아무것도 올리지 않고, 픽업 완료 검증 요청의 key 파라미터에 `def` 대신 옛 키 `abc`를 실어 보냅니다.
4. 검증 API는 이 key가 이 픽업 건을 위해 발급된 것인지 확인하지 않으므로, "S3의 `abc`에 파일이 있으니 업로드 완료"라고 판단합니다 → **픽업이 위조로 통과**됩니다.

```mermaid
sequenceDiagram
    autonumber
    actor Attacker as 공격자
    participant Server as 서버
    participant S3 as S3

    Note over Attacker, S3: 과거 — 민증 사진 업로드
    Attacker->>Server: presigned URL 발급 요청 (민증 사진)
    Server-->>Attacker: key = abc
    Attacker->>S3: PUT abc (민증 사진 업로드)

    Note over Attacker, S3: 이후 — 픽업 완료 사진용 새 key 발급
    Attacker->>Server: presigned URL 발급 요청 (픽업 완료 사진)
    Server-->>Attacker: key = def
    Note over Attacker: def에는 아무것도 올리지 않음

    Note over Attacker, S3: 픽업 완료 검증 요청 — def 대신 옛 key abc 제출
    Attacker->>Server: 픽업 완료 검증(key = abc)
    Server->>S3: abc 존재 확인 (HeadObject)
    S3-->>Server: 존재함
    Server-->>Attacker: 업로드 완료로 판단 (픽업 위조 통과)
```

즉, **"파일 존재 여부"만으로 검증하면 아무 목적의 옛 키나 갖다 붙여 다른 검증을 통과**시킬 수 있습니다.
이를 막기 위해 `UploadSession`을 도입했습니다.

## 2. 방어 아이디어

검증할 때 **key 문자열이나 S3 존재 여부를 먼저 믿지 않습니다.**
발급 시점에 각 키가 어떤 맥락으로 만들어졌는지를 DB(`UploadSession`)에 기록해 두고,
검증할 때 **그 맥락(목적·소유자·대상 리소스)이 지금 요청과 일치하는지**를 먼저 확인합니다.

키 하나는 다음 3가지에 묶입니다.

| 바인딩 | 필드 | 의미 |
| --- | --- | --- |
| 목적 | `purpose` | 민증 / 픽업 / 배달 등 무엇을 위한 키인가 |
| 소유자 | `boormiId` | 이 키를 발급받은 사용자 본인인가 |
| 대상 리소스 | `resourceId` | 이 주문(orderId) 용도로 발급된 키인가 (필요한 목적만) |

## 3. 구현

### 3.1 엔티티 — 발급 맥락 기록

`UploadSession` 은 Presigned URL 1회 발급을 나타냅니다.

```java
public static UploadSession create(UploadPurpose purpose, UUID boormiId, UUID resourceId, String s3Key) {
    UploadSession session = new UploadSession();
    session.uploadSessionId = UUID.randomUUID();
    session.boormiId = boormiId;      // 소유자
    session.purpose = purpose;        // 목적
    session.resourceId = resourceId;  // 대상 주문 (없을 수 있음)
    session.s3Key = s3Key;            // unique
    session.status = UploadSessionCd.ISSUED;
    session.issuedDtm = LocalDateTime.now();
    return session;
}

public boolean matches(UploadPurpose expectedPurpose, UUID expectedBoormiId, UUID expectedResourceId) {
    return purpose == expectedPurpose
            && boormiId.equals(expectedBoormiId)
            && Objects.equals(resourceId, expectedResourceId);
}
```

### 3.2 목적 정의

`resourceScopeRequired` 로 "주문 단위로 묶여야 하는 목적"을 구분합니다.

```java
public enum UploadPurpose {
    ORDER_ITEM_IMAGE(false),
    DREAMI_ID_CARD(false),              // 민증 사진 — 주문과 무관
    DREAMI_CRIMINAL_RECORD(false),
    PICKUP_CERTIFICATION_IMAGE(true),   // 픽업 사진 — orderId 필수
    DELIVERY_CERTIFICATION_IMAGE(true); // 배달 사진 — orderId 필수
    private final boolean resourceScopeRequired;
}
```

### 3.3 키 발급

발급 때마다 랜덤 UUID가 들어간 고유 키를 만들고, 발급 맥락을 세션으로 저장합니다.
키 문자열에 목적이 들어가지만, **보안 판단은 문자열이 아니라 저장된 세션 row로 합니다.**

```java
@Transactional
public PresignedUrlResponseDto issue(UploadPurpose purpose, UUID boormiId, UUID resourceId, String fileName) {
    if (purpose.isResourceScopeRequired() && resourceId == null) {
        throw new BusinessException(UploadErrorCode.MISSING_RESOURCE_ID);
    }
    String key = buildKey(purpose, fileName);                 // uploads/<PURPOSE>/<UUID>-<fileName>
    String url = s3PresignService.generateUploadUrl(key);
    uploadSessionRepository.save(UploadSession.create(purpose, boormiId, resourceId, key));
    return new PresignedUrlResponseDto(url, key);
}
```

### 3.4 검증 — 존재 여부보다 맥락을 먼저 확인

```java
@Transactional(readOnly = true)
public void validateScope(UploadPurpose purpose, UUID boormiId, UUID resourceId, String key) {
    if (!findByKey(key).matches(purpose, boormiId, resourceId)) {
        throw new BusinessException(UploadErrorCode.KEY_OWNER_MISMATCH);
    }
}
```

픽업 완료 검증 경로:

```java
// DeliveryService
private boolean hasPickupPhoto(UUID orderId, UUID dreamiId, String photoKey) {
    uploadSessionService.validateScope(UploadPurpose.PICKUP_CERTIFICATION_IMAGE, dreamiId, orderId, photoKey);
    return s3PresignService.isFileUploaded(photoKey);
}
```

## 4. 이 설계가 공격을 막는 과정

공격자가 옛 민증 키 `abc`로 픽업 검증을 시도하면:

1. `abc` 세션 조회 → `purpose = DREAMI_ID_CARD`, `resourceId = null` 로 저장돼 있습니다.
2. 픽업 검증은 `matches(PICKUP_CERTIFICATION_IMAGE, dreamiId, orderId)` 를 요구합니다.
3. `purpose` 비교에서 `DREAMI_ID_CARD != PICKUP_CERTIFICATION_IMAGE` → **`matches` false**.
4. `KEY_OWNER_MISMATCH` 예외로 즉시 거부합니다. `isFileUploaded(abc)`(S3 존재 확인)까지 **도달조차 못합니다.**

```mermaid
sequenceDiagram
    autonumber
    actor Attacker as 공격자
    participant Server as 서버
    participant DB as UploadSession(DB)
    participant S3 as S3

    Attacker->>Server: 픽업 완료 검증(key = abc)
    Server->>DB: abc 세션 조회
    DB-->>Server: purpose = DREAMI_ID_CARD, resourceId = null

    Note over Server: matches(PICKUP_CERTIFICATION_IMAGE, dreamiId, orderId) 요구
    Note over Server: DREAMI_ID_CARD ≠ PICKUP_CERTIFICATION_IMAGE → false

    Server-->>Attacker: KEY_OWNER_MISMATCH(403) 즉시 거부
    Note over Server, S3: isFileUploaded(abc) 호출 자체가 일어나지 않음
```

즉 "S3에 파일이 있으니 통과"라는 판단이 원천적으로 일어나지 않습니다.
목적뿐 아니라 `boormiId`(본인 키인가)·`resourceId`(이 주문 키인가)까지 함께 검사하므로,
**다른 목적·다른 유저·다른 주문의 키 재사용**이 모두 차단됩니다.

| 재사용 시도 | 차단 근거 |
| --- | --- |
| 민증 키 → 픽업 검증 | `purpose` 불일치 |
| 남의 키 → 내 검증 | `boormiId` 불일치 |
| 다른 주문 픽업 키 → 이 주문 픽업 검증 | `resourceId` 불일치 |

## 5. 정상적으로 업로드가 통과되는 경우

지금까지는 공격 시나리오와 그걸 막는 방어 흐름만 다뤘습니다. 실제로 드리미가 픽업 완료 사진을 올바르게 제출하는 정상 흐름은 이렇게 진행됩니다.

1. 드리미가 픽업 완료 사진을 올리기 위해 `PICKUP_CERTIFICATION_IMAGE` 목적, 자신의 `dreamiId`, 해당 주문의 `orderId`(resourceId)로 presigned URL을 발급받습니다. 서버는 이 맥락을 `UploadSession`에 `purpose = PICKUP_CERTIFICATION_IMAGE`, `boormiId = dreamiId`, `resourceId = orderId`, `status = ISSUED`로 저장하고 key(예: `ghi`)를 돌려줍니다.
2. 드리미는 발급받은 URL로 `ghi` 키에 실제 픽업 완료 사진을 업로드합니다.
3. 픽업 완료를 요청할 때, 방금 발급받은 `ghi` 키를 그대로 제출합니다.
4. 서버는 `ghi` 세션을 조회해 `matches(PICKUP_CERTIFICATION_IMAGE, dreamiId, orderId)`를 확인합니다 — 발급 시점에 저장해둔 값과 지금 요청의 값이 전부 일치하므로 `matches`가 true를 반환합니다.
5. 이제 `isFileUploaded(ghi)`로 S3에 실제 파일이 존재하는지 확인하고, 존재하면 픽업 완료 처리를 진행합니다.

즉 정상 흐름과 공격 시나리오의 차이는 "제출한 key가 이 요청을 위해 발급된 바로 그 key인가"뿐입니다. 정상 흐름에서는 발급받은 key를 그대로 쓰기 때문에 `matches` 검사를 항상 통과하고, 그다음 S3 존재 확인으로 자연스럽게 이어집니다.

```mermaid
sequenceDiagram
    autonumber
    actor Dreami as 드리미
    participant Server as 서버
    participant DB as UploadSession(DB)
    participant S3 as S3

    Dreami->>Server: presigned URL 발급 요청 (픽업 완료 사진, orderId)
    Server->>DB: UploadSession 저장 (purpose=PICKUP_CERTIFICATION_IMAGE, boormiId=dreamiId, resourceId=orderId, key=ghi)
    Server-->>Dreami: key = ghi, presigned URL

    Dreami->>S3: PUT ghi (픽업 완료 사진 업로드)

    Dreami->>Server: 픽업 완료 요청(key = ghi)
    Server->>DB: ghi 세션 조회
    DB-->>Server: purpose=PICKUP_CERTIFICATION_IMAGE, boormiId=dreamiId, resourceId=orderId

    Note over Server: matches(PICKUP_CERTIFICATION_IMAGE, dreamiId, orderId) → true

    Server->>S3: ghi 존재 확인 (HeadObject)
    S3-->>Server: 존재함
    Server-->>Dreami: 픽업 완료 처리
```
