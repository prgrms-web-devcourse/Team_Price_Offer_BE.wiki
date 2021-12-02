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

