> 관련 PR: [#42 BE/Feat : 세션 기반 인증 및 로그인/로그아웃/내 정보 API](https://github.com/softeerbootcamp-8th/WEB-Team3-NaengSam/pull/42)
>
> 관련 이슈: `#37`
>
> 관련 커밋: `afc032b`(세션·커스텀 어노테이션), `ce29f2c`(로그인/로그아웃/내정보 API), `294bf73`(중복 로그아웃 방어)

---

## 1. 배경 (무엇을 결정해야 했나)

로그인 / 로그아웃 / 내 정보 조회 API(`#37`)를 구현하려면 "요청을 보낸 사람이 누구인지"를 서버가 판단하는 인증 방식을 먼저 정해야 했다.
후보는 크게 두 가지였다.

- **세션(Session) 기반** — 서버가 로그인 상태를 보관하고, 클라이언트는 세션 ID(쿠키)만 들고 다닌다.
- **토큰(JWT 등) 기반** — 서버는 상태를 보관하지 않고, 클라이언트가 서명된 토큰을 매 요청에 실어 보낸다.

이 문서는 두 방식을 비교하고, **왜 이번 단계에서 세션 방식을 선택했는지** 그 고민 과정과 구현, 그리고 세션으로 얻은 이점을 정리한다.

---

## 2. 세션 방식 vs 토큰 방식 비교

| 관점 | 세션(Session) | 토큰(JWT) |
| --- | --- | --- |
| 상태 저장 위치 | **서버(인메모리 / 톰캣)** | 클라이언트 (서버 무상태) |
| 서버가 들고 있는 것 | 세션 저장소 + 세션 ID 쿠키 | 없음 (서명 검증만) |
| **로그아웃 / 강제 만료** | `session.invalidate()` 한 줄로 **즉시** 무효화 | 서버가 못 지움 → 블랙리스트 저장소 별도 필요 |
| 중복 로그인 / 세션 제어 | 서버가 세션을 쥐고 있어 **제어 가능** | 토큰을 회수할 수 없어 어려움 |
| 확장성(scale-out) | 세션 공유(Redis 등) 필요 | 무상태라 수평 확장 유리 |
| 페이로드 노출 | 쿠키엔 의미 없는 ID만 | 토큰에 클레임이 담겨 노출·크기 증가 |
| 구현 부담 | 서블릿 `HttpSession` 내장 → **외부 의존성 0** | 서명·만료·리프레시·검증 로직 직접 구현 |
| 만료/갱신 | 컨테이너가 관리 | Access/Refresh 토큰 재발급 흐름 필요 |

---

## 3. 고민 과정 (왜 세션으로 기울었나)

### 3-1. 당장 필요한 요구사항은 어떤것인가.
이번 마일스톤의 핵심은 **로그인 상태 유지 · 로그아웃 · 본인 식별**이다.
"여러 서버로 수평 확장"이나 "모바일/서드파티 클라이언트에 토큰 배포" 같은, **토큰이 결정적으로 유리해지는 요구사항은 아직 없다.**
즉, 토큰의 최대 장점(무상태 수평 확장)이 지금은 실익이 없는 반면, 토큰의 비용(서명·만료·리프레시·블랙리스트 설계)은 즉시 발생한다.

### 3-2. "로그아웃을 서버가 확실히 통제할 수 있어야 한다"
JWT는 한 번 발급되면 만료 전까지 서버가 회수하지 못한다. 즉시 로그아웃·강제 만료를 하려면 결국 서버에 블랙리스트(상태)를 두어야 하는데, 그러면 "무상태"라는 토큰의 장점이 희석된다.
세션은 `invalidate()` 한 번으로 서버가 상태를 직접 지우므로, **로그아웃과 중복 로그인 제어 요구를 가장 단순하게 만족**한다. 

### 3-3. 팀 규모·현재 인프라에 맞는 "가장 단순한 것"
현재 우리 프로젝트는 큰 규모의 서버, 다중분산서버가 아니라 단일 서버에 적은 트래픽을 기준으로 한다. 따라서 5주간의 프로젝트에서 사용할 인증,인가 서비스에서 복잡한 로직이 필요하지 않다고 판단했다. 또한 서블릿 컨테이너(톰캣)가 세션 생성·만료·쿠키 발급을 이미 다 해준다. 외부라이브러리 없이 인증을 붙일 수 있고, 보안적으로 검증에 취약한 서명/만료 로직을 직접 굴릴 필요가 없다.
"필요해지기 전에 복잡한 아키텍처를 미리 도입하지 않는다"는 판단이었다.

### 3-4. 쉽게 구현 변경이 가능핟로ㅗㄱ
세션 접근을 `LoginSession` 래퍼와 `@LoginUser` / `@LoginRequired` 어노테이션 뒤로 **캡슐화**했다.
컨트롤러·서비스는 "현재 사용자 UUID"만 받을 뿐, 그게 세션에서 왔는지 토큰에서 왔는지 모른다. 따라서 인증인가와 서비스,컨트롤러 로직의 역할을 분리하였고,
훗날 수평 확장이 필요해지면 **ArgumentResolver 내부만 토큰 파싱으로 교체**하면 되고, 도메인 코드는 건드리지 않는다.

> **결론:** 토큰의 장점은 지금 실익이 없고 비용은 즉시 발생한다. 세션은 현재 요구를 최소 비용으로 만족시키며, 캡슐화 덕분에 미래의 토큰 전환도 열려 있다. → **세션 채택.**

---

## 4. 구현

### 4-1. 전체 구조
```
[요청]
  │  쿠키(JSESSIONID)
  ▼
LoginCheckInterceptor      ← @LoginRequired 붙은 핸들러의 로그인 여부 검사 (없으면 401)
  │
  ▼
LoginUserArgumentResolver  ← @LoginUser UUID 파라미터에 현재 사용자 식별자 주입
  │
  ▼
Controller / Service       ← "현재 사용자 UUID"만 다룸 (세션을 직접 모름)
```

세션 관련 코드는 모두 `global/session` 패키지에 모았고, `WebConfig`에서 인터셉터·리졸버를 등록한다.

### 4-2. `LoginSession` — 서블릿 세션 래퍼
문자열 키 접근과 캐스팅을 한 곳에 모아 **타입 안전하게** 세션을 다룬다. 세션 생성·만료·쿠키는 여전히 톰캣이 관리한다.

```java
public void login(UUID boormiId) {                 // 로그인 사용자 식별자 저장
    session.setAttribute(SessionConst.LOGIN_USER, boormiId);
}
public Optional<UUID> boormiId() { ... }           // 저장된 식별자 조회
public void invalidate() {                         // 로그아웃 = 세션 무효화
    try { session.invalidate(); }
    catch (IllegalStateException alreadyInvalidated) { } // 중복 로그아웃 방어
}
```

### 4-3. 커스텀 어노테이션 — 세션을 직접 만지지 않게
- **`@LoginUser`** : 컨트롤러 파라미터에 현재 로그인 사용자 UUID를 주입. 세션이 없으면 `UNAUTHORIZED`. → **파라미터 존재 자체가 "로그인 필수"를 의미**한다.
- **`@LoginRequired`** : 사용자 식별자는 필요 없고 로그인 여부만 검사하면 되는 핸들러(또는 클래스)용. `LoginCheckInterceptor`가 검사.

```java
@GetMapping("/me")
public UserDto me(@LoginUser UUID boormiId) {       // 세션 접근 코드 0줄
    return userService.getUserInfo(boormiId);
}
```

### 4-4. 로그인 / 로그아웃 흐름
```java
@PostMapping("/login")
public void login(@Valid @RequestBody LoginRequest request, HttpServletRequest httpRequest) {
    UUID boormiId = userService.login(request);      // 검증은 서비스가, 세션 저장은 컨트롤러가
    LoginSession.create(httpRequest).login(boormiId);
}

@PostMapping("/logout")
public void logout(@LoginUser UUID boormiId, HttpServletRequest httpRequest) {
    LoginSession.current(httpRequest).ifPresent(LoginSession::invalidate);
}
```

- 인증 실패는 `BusinessException` → `GlobalExceptionHandler`가 **공통 포맷의 401 응답**으로 변환.
- `void` 반환도 `CommonResponseAdvice`가 성공 공통 응답으로 감싼다.

---

## 5. 세션으로 얻은 이점 (정리)

1. **외부 의존성 없음** — 서블릿 `HttpSession` 내장 기능만으로 인증 완성. 서명/만료/리프레시 같은 직접 구현 부담이 없다.
2. **즉시 로그아웃·강제 만료** — `invalidate()` 한 줄. 블랙리스트 저장소가 필요 없다.
3. **중복 로그인/로그아웃 제어가 쉽다** — 서버가 상태를 쥐고 있어 방어 로직을 세션 계층에서 단순하게 처리(`294bf73`).
4. **도메인 코드가 인증 방식을 모른다** — `@LoginUser` / `LoginSession` 캡슐화로 컨트롤러·서비스는 "현재 사용자 UUID"만 다룬다. 관심사가 깔끔히 분리됐다.
5. **확장 여지 확보** — 수평 확장이 필요해지면 세션 저장소를 Redis로 옮기거나(세션 유지) ArgumentResolver를 토큰 파싱으로 교체하면(토큰 전환) 되고, **도메인 코드는 그대로**다.
6. **작은 페이로드** — 쿠키에는 의미 없는 세션 ID만 오간다. 토큰처럼 클레임이 노출되거나 요청 크기가 커지지 않는다.

---

## 6. 남은 과제 / 트레이드오프

세션 방식의 대가와, 이번 PR 리뷰에서 나온 후속 과제도 함께 기록한다.

- **수평 확장 시 세션 공유 필요** — 인메모리 세션은 서버 인스턴스가 늘면 공유가 안 된다. 확장 시점에 Redis 세션 등 도입 검토.
- **비밀번호 평문 비교** — 현재는 평문 비교(`UserService`의 TODO). SHA-256(MessageDigest) 등 해싱 도입 필요.
- **세션 고정(Session Fixation)** — 로그인 성공 시 세션 ID 재발급 검토.
- **인증 테스트 보강** — 로그인 실패/정지·탈퇴 계정/중복 로그아웃/비로그인 `/me` 401 시나리오 테스트 추가.
- **`@LoginRequired` 실사용처** — 현재는 향후 "로그인만 필요하고 사용자 식별자는 불필요한" 엔드포인트를 위한 선제 준비. 실제 사용처 확정 필요.
