> ### [인증과 인가](#인증과-인가-1)
> - 인증 (Authentication)
> - 인가 (Authorization)
> - 구글 소셜 로그인에서 인증과 인가
> ### [GoogleStrategy와 Passport 처리 순서](#googlestrategy와-passport-처리-순서-1)
> ### [구글 소셜로그인 구현 시 고려한 사항](#구글-소셜로그인-구현-시-고려한-사항-1)
> 1. 기본 서버 구조를 따르지 않은 이유
> 2. 쿼리 스트링 대신 쿠키를 사용한 이유
> 3. res.json이나 res.send 대신 res.redirect를 사용하는 이유

---

# 인증과 인가
## 인증 (Authentication)
- 사용자가 <b>`누구인지`</b>를 확인하는 과정
- "누구인가"
- <i>예) 회사 시스템에 로그인할 때, 사용자가 맞는지 확인하는 과정 (아이디와 비밀번호 입력)</i>

## 인가 (Authorization)
- 인증된 사용자가 <b>`특정 리소스나 서비스에 접근`</b>할 수 있는지, <b>`어떤 권한`</b>을 가지는지를 판단하는 과정
- "어떤 권한이 있는가"
- <i>예) 로그인 후, 사용자가 특정 파일을 열거나 수정할 수 있는 권한이 있는지 결정하는 과정</i>

## 구글 소셜 로그인에서 인증과 인가
- <b>인증</b> : 구글 계정으로 로그인하여 사용자가 누구인지를 확인
- <b>인가</b> : 인증된 사용자가 구글 계정의 이메일, 프로필 등의 정보에 접근할 수 있는 권한을 부여

----

# GoogleStrategy와 Passport 처리 순서
1. 구글 로그인 요청 (사용자가 버튼 클릭) 
2. 서버의 `/api/v1/auth/google` 라우터 진입
3. Passport 미들웨어<i>(googleStrategy 실행)</i>가 구글 로그인 페이지로 리다이렉션
4. 사용자가 구글 인증 후, 구글에서 설정해준 리다이렉션 URI(`/api/v1/auth/google/callback`)로 리다이렉트 
5. Passport.authenticate('google')이 구글에서 전달한 인증 결과를 처리<i>(googleStrategy 실행)</i>하고, 인증된 사용자 정보가 req.user에 저장됨.
6. req.user에서 사용자 정보를 바탕으로 JWT 토큰 생성
7. 토큰을 쿠키에 저장
8. 클라이언트의 메인페이지로 리다이렉션

----

# 구글 소셜로그인 구현 시 고려한 사항

## 1. 기본 서버 구조를 따르지 않은 이유
- Passport가 **미들웨어**이기 때문에 **인증과정을 라우터 레벨에서 직접 처리**해야 하기 때문임.
- Passport 미들웨어를 라우터에서 사용하지 않고, 서버의 기본 구조(라우터 → 컨트롤러 → 서비스) 방식으로 진행하게 된다면<i>(예: 서비스단에서 passport를 활용)</i>, 인증 과정이 완료되지 않아 **요청이 pending 상태**로 남게 됨.

## 2. 쿼리 스트링 대신 쿠키를 사용한 이유 
- 개발 환경에서는 res.redirect()로 쿼리 스트링에 토큰을 담아 리다이렉션하는 방식이 잘 동작하였음.
- 하지만 배포 환경에서 아래와 같은 문제가 있었음.
- **리다이렉션시 토큰 소실** : URL에 토큰을 쿼리 스트링으로 포함시키면, 리다이렉션된 페이지(클라이언트의 메인페이지)에서 토큰이 사라지는 현상이 발행하였음. <br>
- **URL 토큰 노출 위험** : 쿼리스트링으로 토큰을 전달하면 URL로 전송되기 때문에 노출의 위험이 있음.
→ **쿠키에 토큰을 담는 로직으로 변경**함.

## 3. res.json이나 res.send 대신 res.redirect를 사용하는 이유
- 구글 인증 콜백(`auth/google/callback`)은 **우리 서버가 클라이언트**로 동작하는 특수한 상황임.
- 따라서 **response는 우리 서버로 전송**되며, 최종적으로 프론트엔드 주소로 리다이렉션해야 함.

---

### 참고 링크
- **passport 관련**
  - https://www.npmjs.com/package/passport-oauth2-middleware
  - https://www.passportjs.org/concepts/authentication/middleware/
  - https://www.passportjs.org/packages/passport-google-oauth20/
  - https://upscalix.medium.com/how-to-implement-google-oauth-2-with-passport-in-express-application-cb37ea118f44

- **쿠키 관련**
  - https://ko.javascript.info/cookie#ref-237

- **구글 소셜로그인 관련**
  - https://developers.google.com/identity/protocols/oauth2/web-server?hl=ko#authorization-errors-redirect-uri-mismatch
  - https://cloud.google.com/identity-platform/docs/use-rest-api?hl=ko