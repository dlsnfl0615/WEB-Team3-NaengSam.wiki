
이 서비스에서 평소 실시간 알림은 **SSE(Server-Sent Events)** 로 보낸다.

문제는 SSE가 **앱이 열려 있어야만 살아 있는 연결**이라는 점이다. 드리미가 폰을 주머니에 넣고 화면을 끄면 연결이 끊기고, "새 배달 요청이 왔어요"를 전달할 방법이 사라진다.

또한, 웹브라우저로 동작하는 특성상, 드리미(배달원)이 핸드폰 화면을 꺼버리거나 앱을 실수로 종료하는 상황에, 라이더에게 다시 GPS 전송을 위한 화면을 켜주기를 요청할 때에도 필요하다.

웹 푸시가 그 구멍을 메운다. 브라우저 벤더의 푸시 서버(구글 FCM, 애플 APNs 등)를 거쳐 **앱이 닫혀 있어도** 잠금화면에 알림을 띄운다.

> (참고)
웹 푸시는 웹페이지의 실행 상태가 아니라, **OS 레벨의 푸시 시스템**과 백그라운드에서 동작하는 서비스 워커(Service Worker)를 기반으로 작동하기 때문.
쉼,부름은 PWA(Progressive Web App)을 사용하니깐 필요함.
> 

---

### 웹푸시는 어떻게 앱이 꺼져있어도 알림이 오는가?

웹 푸시에는 **우리가 만들지 않은 제3자**가 끼어 있는 게 핵심이다.

```
┌─────────────┐   ┌──────────────┐   ┌───────────────┐   ┌────────────┐
│  React 앱   │   │  서비스워커     │   │  푸시 서비스     │    │  우리 서버  │
│  (화면)      │   │  (sw.ts)     │   │ 구글/애플 운영    │   │ Spring Boot│
└─────────────┘   └──────────────┘   └───────────────┘   └────────────┘
   탭이 닫히면      탭이 닫혀도 살아      우리 코드 아님       발송 주체
     죽음            있음(백그라운드)
```

**서비스워커**(`frontend/src/sw.ts`)가 열쇠다. 웹페이지와 별개로 브라우저가 백그라운드에서 돌리는 작은 JS 프로그램이라, 탭이 닫혀도 살아 있다. 푸시를 실제로 받아 알림을 띄우는 건 React 앱이 아니라 이 친구다.

**푸시 서비스**가 필요한 이유는 우리 서버가 사용자 폰으로 직접 못 보내기 때문이다. 폰의 IP를 알 수도 없고 폰이 자고 있을 수도 있으니, 벤더가 운영하는 중계소에 맡긴다.

---

### 웹푸시 등록 흐름

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as React 앱
    participant B as 브라우저/서비스워커
    participant P as 푸시 서비스
    participant S as 우리 서버

    U->>A: "알림 켜기" 버튼 클릭
    A->>S: GET /api/v1/push/vapid-public-key
    S-->>A: { publicKey }
    A->>B: Notification.requestPermission()
    B->>U: 권한 팝업
    U-->>B: 허용
    A->>B: pushManager.subscribe(publicKey)
    B->>P: 구독 생성 요청
    P-->>B: endpoint + p256dh + auth
    A->>S: POST /api/v1/push/subscriptions
    S->>S: PUSH_SUBSCRIPTION 테이블에 upsert
```

| 값 | 의미 |
| --- | --- |
| `endpoint` | "이 기기로 보내려면 이 URL로 POST하세요"라는 **배달 주소**. 기기·브라우저·서비스워커 조합마다 유일 |
| `p256dh` | 페이로드 암호화용 클라이언트 공개키 (base64url) |
| `auth` | 페이로드 암호화용 인증 시크릿 (base64url) |

**VAPID란?**

VAPID는 **우리 서버의 신분증**이다. P-256 키 쌍을 만들어 공개키는 브라우저에, 개인키는 서버 환경변수에 둔다. 서버가 푸시를 보낼 때 개인키로 서명하면, 푸시 서비스가 "이 요청이 진짜 쉼,부름 서버에서 온 게 맞나"를 검증한다. 아무나 남의 endpoint로 스팸 푸시를 못 보내는 이유다.

```bash
npx web-push generate-vapid-keys   # 저장소 밖에서 한 번만 생성
```

---

### 사용자가 만약 외부 브라우저로 접속한다면?

<img width="1080" height="2340" alt="image" src="https://github.com/user-attachments/assets/badb5d75-4238-467a-8de2-2b612115c68d" />


언급했듯이, 핵심 상태 변화 알림은 SSE로 수행됨.
WebPush는 선택적임.

---

### 알림이 늦게 도착하는 경우?

6.2 TTL이 최악의 실패 모드를 막는다

오퍼 푸시의 TTL은 오퍼 TTL과 같은 30초다. 푸시 서비스가 30초 안에 전달하지 못하면 **폐기**한다.

이게 없으면 5분 뒤 폰이 깨어나며 "새 배달 요청!" 알림이 뜨고, 사용자가 앱을 열었더니 아무것도 없는 최악의 경험이 된다. **늦게 도착하는 wake-up은 없느니만 못하다.**

TTL이 1분 이하면 `Urgency: high`가 자동으로 붙어 잠든 기기를 실제로 깨운다. 배달 진행 상태처럼 TTL이 분·시간 단위인 알림은 기본 우선순위로 두어 기기 배터리 정책을 존중한다. `WebPushSender.HIGH_URGENCY_TTL_THRESHOLD`

---

### SSE vs WebPush (+스레드)

- SSE는 단일스레드 모델
- WebPush는 멀티스레드 모델
    - [WebPush의 순서 보장](#웹푸시의-순서-보장)
    - WebPush는 애초에 순서 보장을 못함.
    또한 외부 HTTP 호출이라 Blocking 시간이 오래걸릴 수 있음
- **순서 보장 관점에서의 SSE vs WebPush**
    - SSE는 현재 구조에서 순서 보장을 무조건 해야한다
    ⇒ SSE로 받은 응답에 따라 매칭 팝업을 띄우고, 내리고 등의 가장 핵심적인 작업이 있음
    (SSE를 놓치면 화면이 틀어진다)
    (예를 들어 매칭 팝업 열림보다 매칭 팝업 닫힘이 먼저 알림이 간다면?)
    - 웹푸시는 보조적인 용도임. 설령 SSE보다 웹푸쉬가 먼저 도착해도, 매칭 팝업은 안뜬다.
- 그리고 WebPush는 실패해도 재시도 하지 않는다 (재시도해서 도착할 때쯤이면 알림이 이미 낡았다)
- SSE와 WebPush모두 기존 매칭용 스레드에 블로킹을 발생시키지 않는다.
예를 들어 어떤 특수한 상황으로, SSE로 알림을 보내는 메소드에서 10초의 대기가 발생해도,
막히지 않음.
    
    ```java
    public void send(UUID userId, SseEventType type, Object payload) {
        sender.submit(() -> registry.send(userId, type.eventName(), payload));
    }
    ```
    
    submit을 하고 다시 돌아가기 때문.
    ⇒ 여기서 발생하는 SSE 유실 문제는 [SSE의 유실](https://app.notion.com/p/SSE-3bd98ed68a73800b8af7d37ca37702ec?pvs=21) 
    
- SSE가 단일스레드가 아니라 순서가 뒤집혀버리면?
    
    > 같은 드리미에게 `offer_popup` → `offer_closed`가 뒤집혀 도착하면, 이미 닫힌 오퍼의 팝업이 뒤늦게 뜨고 **닫을 신호는 이미 지나갔으므로 영영 사라지지 않는다.** 30초짜리 오퍼에서 죽은 팝업을 쳐다보게 된다.
    > 

---

### SSE의 유실

- SSE는 사실 최대한 유실되면 안된다.
- 하지만 유실된다면?
- SSE 자체 복구를 배제하고 생각해도, 결국 SSE가 알려주는 그 "상태변화"는 복구가 되어야함
(예를 들어 픽업을 완료했다는 것을 SSE로 알려주는데, 이 과정에서 유실이 되어도 
부르미는 픽업 완료를 인지해야한다)
- 그래서 우리는 SSE가 유실된다면, DB에 영속화된 상태를 HTTP Polling으로 받아옴
(SSE가 재연결될 때까지 HTTP Polling)
    - 이를 통해 부르미에게 가는 "픽업 완료"알림이 가 SSE가 유실되더라도,
    Polling을 이용해서 쉽게 상태 조회 HTTP로 "픽업 완료"상태를 복구할 수 있음

---

### 웹푸시의 순서 보장

- 웹푸시는 순서를 보장하지 않는다.

| 브라우저 | endpoint 호스트 | 운영 |
| --- | --- | --- |
| Chrome / Edge | [fcm.googleapis.com](http://fcm.googleapis.com/) | Google |
| Firefox | [updates.push.services.mozilla.com](http://updates.push.services.mozilla.com/) | Mozilla |
| Safari (iOS/macOS) | [web.push.apple.com](http://web.push.apple.com/) | Apple |

엔드포인트 호스트가 다름. 
심지어 같은 브라우저 내에서도 순서 역전 현상이 발생할 수 있음.
(여러 이유가 있음)
(이유 중에 하나는 **Service Worker 비동기 처리:** 브라우저 내부로 푸시 이벤트가 거의 동시에 도달하더라도, 서비스 워커의 `push` 이벤트 리스너 처리 순서가 보장되지 않습니다)

이런 이유로 웹푸시 서비스의 경우 스레드를 여러개(가상스레드 4개) 사용해서 효율을 높임.### 