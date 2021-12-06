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

#### 응답코드 (미정)
|statusCode|message|
|--|--|
|200|"Success"|
|500|"알 수 없는 서버 오류가 발생했습니다."|