# **multer**
- 파일 업로드에 사용되는 multipart/form-data를 다루는 Node.js 라이브러리
- https://github.com/expressjs/multer
- **multer에서 제공하는 옵션**
  - `storage` : 파일이 저장 될 위치 및 파일 이름 제어
    - diskStorage() : 디스크에 저장
    - memoryStorage() : 메모리에 저장, 기본값, 파일 속성은 buffer
  - `fileFilter` : 어떤 형식의 파일을 허용할지 제어
  - `limits` : 필드명, 값, 파일 개수, 파일 용량, multipart 폼의 인수 개수, 헤더 개수 제헌 설정
  - `preservePath` : 파일의 전체 경로를 유지할지 여부
- **diskStorage()의 옵션**
  - `destination(문자열 속성)` : 파일이 저장될 장소 지정
  - `filename(함수)` : 저장될 때의 파일명

# **multer을 사용한 Node.js의 이미지 업로드 과정**
1. `multer를 사용하여 이미지 업로드` : 미들웨어인 multer을 이용하여 특정 바이너리 데이터 파일(이미지)가 포함된 Form data를 처리함.
2. `VM 찾기` : 애플리케이션을 호스팅 할 VM환경을 provisioning하거나 직접 컴퓨터를 하나 마련함.
ex. AWS EC2 (Elastic Compute Cloud)
3. `이미지 업로드` : VM 설정 이후 Multer 미들웨어를 활용하여 특정 API 엔드포인트를 통해 이미지를 수신함. Multer는 VM 파일 시스템의 지정된 경로에 이미지를 저장함.
4. `프론트엔드에서 이미지 접근` : 업로드된 이미지를 제공하도록 VM에서 NGINX(또는 유사한 웹 서버 소프트웨어)를 구성

# **테스트 방법**
* **Post Man** : Body - form-data
* **ThunderClient** : Body - form - Files (profileImage / 파일 업로드)
![multer 성공](https://github.com/HoneyTouse/HoneyTouse_BE/assets/127278410/02852b28-20ed-4d9b-b0f2-b05e93720154)

# **우리 서버에서의 이미지 처리 로직**