# 일반 로그인 시퀀스 다이어그램

![일반로그인시퀀스다이어그램](https://github.com/user-attachments/assets/65a23ab3-4556-4c39-8f16-38146164db59)

<details>
<summary>텍스트</summary>

```
@startuml
actor 사용자
participant "로그인 페이지 (프론트엔드)" as 프론트엔드
participant "인증 (백엔드)" as 백엔드
== 로그인 시퀀스 ==

사용자 -> 프론트엔드 : 사용자 로그인 정보 입력 (이메일, 비밀번호)
사용자 -> 프론트엔드 : 로그인 버튼 클릭
프론트엔드 -> 백엔드 : POST /auth/sign-in (로그인 정보 전송)
백엔드 -> 백엔드 : 사용자 정보 검증

alt 로그인 성공
    백엔드 -> 프론트엔드 : return 값으로 accessToken (10분) 전송 \n 쿠키에 refreshToken (1시간) 전송
    프론트엔드 -> 프론트엔드 : 액세스 토큰을 로컬 스토리지에 저장
    프론트엔드 -> 사용자 : 메인 페이지로 리다이렉트
    프론트엔드 -> 사용자 : 헤더의 텍스트가 '로그인'에서 '로그아웃'으로 변경
else 로그인 실패
    백엔드 -> 프론트엔드 : 사용자 로그인 거부
    프론트엔드 -> 사용자 : 로그인 실패 안내 문구, 로그인 폼 지우기
end

== 액세스 토큰 갱신 ==
alt 액세스 토큰 만료 후 401 에러
    프론트엔드 -> 백엔드 : POST /auth/refresh-access-token 
    백엔드 -> 프론트엔드 : 쿠키의 refreshToken 유효한지 검사 \n 새로운 accessToken 리턴
    프론트엔드 -> 프론트엔드 : 새로운 accessToken을 로컬 스토리지에 저장
end
alt refreshToken 만료 후 401 에러
    프론트엔드 -> 백엔드 : POST /auth/refresh-access-token
    백엔드 -> 프론트엔드 : 쿠키의 refreshToken 유효한지 검사 \n 토큰 유효기간이 만료된 경우 401 에러 리턴
    프론트엔드 -> 사용자 : 로그인 페이지로 리다이렉트
end
@enduml
```

</details>

***

# 구글 로그인 시퀀스 다이어그램

![구글소셜로그인시퀀스다이어그램](https://github.com/user-attachments/assets/50900f35-bb25-481d-8ba7-0424c60fdca4)


<details>
<summary>텍스트</summary>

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

</details>
