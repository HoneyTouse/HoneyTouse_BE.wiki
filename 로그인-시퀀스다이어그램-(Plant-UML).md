# 일반 로그인 시퀀스 다이어그램

<details>
<summary>텍스트</summary>

</details>


# 구글 로그인 시퀀스다이어그램
```
@startuml
actor User as "사용자"
entity "프론트엔드 (클라이언트)" as Frontend
entity "백엔드 (서버)" as Backend
entity "구글 인증 서버" as GoogleAuth

User -> Frontend: 구글 로그인 클릭
Frontend -> Backend: GET /auth/google 요청
Backend -> GoogleAuth: 리다이렉션 (GET /auth/google)
GoogleAuth -> User: 구글 로그인 페이지 표시
User -> GoogleAuth: 로그인 및 권한 부여
GoogleAuth -> Backend: 인증 코드 (GET /auth/google/callback?code=인증코드)
Backend -> GoogleAuth: POST /token (인증 코드로 액세스 토큰 요청)
GoogleAuth -> Backend: 액세스 토큰 및 리프레시 토큰 응답
Backend -> Frontend: 쿠키에 accessToken 설정 \n 메인 페이지로 리다이렉션
Frontend -> User: 메인 페이지 표시 (인증된 상태)

== 토큰 이동 및 쿠키 삭제 ==
Frontend -> Frontend: 쿠키에서 accessToken을 로컬 스토리지로 이동
Backend -> Frontend: 쿠키 5초 후 삭제
```