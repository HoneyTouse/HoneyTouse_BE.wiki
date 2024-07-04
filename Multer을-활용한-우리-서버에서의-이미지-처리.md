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
<details>
<summary><i>ThunderClient로 테스트 결과</i></summary>
<div markdown="1">

![multer 성공](https://github.com/HoneyTouse/HoneyTouse_BE/assets/127278410/02852b28-20ed-4d9b-b0f2-b05e93720154)

</div>
</details>

# **우리 서버에서의 이미지 처리 로직**
## 1. multer와 관련된 환경 설정
  - express에 내장된 미들웨어 기능을 활용하여 path로 지정된 디렉토리의 정적 파일을 설정한다.<br>
```
expressApp.use(express.static(path.join(__dirname, 'public')));
```
  - public 폴더 안에 정적파일을 저장하는 경우 : 'public'이라는 경로를 지정하지 않아도 됨.<br>
```
예) hostURL이 http://localhost:3000인 경우
http://localhost:3000\uploads\profileImage-1719990558676.png
```
- multer과 관련된 설정(업로드 경로, 파일 이름)을 세팅함.

<details>
<summary><i>misc/multerConfig.js</i></summary>
<div markdown="1">

```
const multer = require('multer');
const path = require('path');

class MulterConfig {
  constructor(uploadDir = './src/public/uploads', fieldName = 'profileImage') {
    this.uploadDir = uploadDir;
    this.fieldName = fieldName;
    this.storage = this.createStorage();
    // 단일 파일 업로드, 필드 이름은 'profileImage'
    this.upload = multer({ storage: this.storage }).single('profileImage');
  }

  createStorage() {
    return multer.diskStorage({
      destination: (req, file, cb) => {
        cb(null, this.uploadDir);
      },
      filename: (req, file, cb) => {
        cb(
          null,
          file.fieldname + '-' + Date.now() + path.extname(file.originalname),
        );
      },
    });
  }

  getUploadHandler() {
    return this.upload;
  }
}

module.exports = MulterConfig;
```
</div>
</details>

## 2. 이미지 업로드 API 생성
- 사용자의 이미지를 업로드하고, 해당 이미지의 URL을 사용자 정보에 저장함.

<details>
<summary><i>service/authService.js</i></summary>
<div markdown="1">

```
// 프로필 이미지 변경
  async uploadProfileImage(req) {
    return new Promise((resolve, reject) => {
      multerConfig.getUploadHandler()(req, null, async (err) => {
        if (err) {
          console.error('Error uploading profile image:', err);
          reject({
            success: false,
            message: 'Failed to upload profile image.',
          });
        } else {
          try {
            const imageUrl = req.file.path;

            // JWT 토큰에서 사용자 이메일을 추출하여 사용자 정보 가져오기
            const token = req.headers.authorization.split(' ')[1];
            const decodedToken = jwt.verify(token, config.jwtSecret);
            const userId = decodedToken.id;

            // 사용자 찾기
            let user = await userDAO.findById(userId);

            if (!user) {
              throw new AppError(
                commonErrors.resourceNotFoundError,
                '해당 이메일로 가입한 회원이 없습니다.',
                400,
              );
            }

            // 사용자 정보 업데이트
            user.profileImage = imageUrl.replace('src\\public\\', '');

            const newProfileImage = user.profileImage;

            user = await userDAO.updateById(userId, {
              profileImage: newProfileImage,
            });

            resolve({ success: true, imageUrl: newProfileImage });
          } catch (error) {
            console.error('Error saving profile image URL:', error);
            reject({
              success: false,
              message: 'Failed to save profile image URL.',
            });
          }
        }
      });
    });
  }
```

</div>
</details>


## 3. 이미지 유효성 검사 유틸리티 작성
- 서버 내 이미지 파일의 존재 여부를 확인함.
  - 이미지 존재 O : 해당 URL을 반환
  - 이미지 존재 X : 빈 문자열을 반환<br>
  → 프론트엔드에서 기본 프로필 이미지를 사용할 수 있도록 함.

<details>
<summary><i>misc/profileImageUtils.js</i></summary>
<div markdown="1">

```
const path = require('path');
const fs = require('fs/promises');

async function getProfileImageUrl(profileImageUrl) {
  const folderpath = path.join('src', 'public');
  const imagePath = path.join(folderpath, profileImageUrl);

  try {
    // 이미지 경로가 유효하면 해당 url 반환
    await fs.access(imagePath);
    return profileImageUrl;
  } catch (error) {
    // 그렇지 않으면 빈 문자열 반환
    console.error(`Error accessing profile image`, error);
    return '';
  }
}

module.exports = getProfileImageUrl;
```

</div>
</details>