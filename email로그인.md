## Request

### Header

- Content-Type: application/json

### Body

| 필드     | 타입   | 설명     |
| -------- | ------ | -------- |
| email    | STRING | 이메일   |
| password | STRING | 비밀번호 |



## Response

### Header

- token: jwt.token.here

### Body

returns [Member](./Response_Format#Member)

#### 예시
|statusCode|message|
|--|--|
|200|"Success"|
|400|"해당 아이디가 존재하지 존재하지 않습니다."|
|400|"아이디 혹은 비밀번호가 잘못되었습니다."|
|500|"알 수 없는 서버 오류가 발생했습니다."|