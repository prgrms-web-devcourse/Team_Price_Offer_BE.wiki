## Request

### Header
- Content-Type: multipart/form-data

### Request Body(?)

| 변수              | 타입   | 설명          |비고|
| ----------------- | ------ | ------------- |--|
| images          | MultipartFile: list |  이미지 파일 리스트 ||

## Response

### Header
- Content-Type: application/json

### Body
returns [ImageUrls](./Response_Format#ImageUrls)

#### 응답코드
|statusCode|message|
|--|--|
|200|"Success"|
|400|"변환할 이미지가 존재하지 않습니다."|
|400|"파일 사이즈는 최대 5MB 이하여야 합니다."|
|500|"이미지 파일을 전환하는데 실패했습니다."|
|500|"서버에서 내부적으로 에러가 발생했습니다."|