

### 이미지를 저장할 수 있다.

- `JPG`, `JPEG`, `PNG`, `GIF` 타입의 이미지를 저장할 수 있다.

- `10MB` 이하, 파일 이름 길이가 100 이하여야 한다.

- `Category`, `Uploader Id`를 필수로 입력받는다.

<br>

### 이미지를 조회할 수 있다.

가상의 경로 `/images`를 루트로 하여 이미지를 조회할 수 있다.

> 예: /images/1/algo/22-12-07/01-31-34-캡처.JPG

실제 서버에 저장되는 위치는 nginx 프록싱을 통해 숨김

### API

|METHOD|URI|Request|Response|Description|
|---|---|--------------|-----------------|-----------------------|
|POST|/api/v1/images|{'uploader': number, 'category': string, 'image': MultipartFile}|{'imagePath': string}|이미지 업로드|