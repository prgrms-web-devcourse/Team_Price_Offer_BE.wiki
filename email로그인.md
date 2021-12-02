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

User

```json
{
  "code": 200,
  "message": "Success",
  "data": {
    "member": {
      "id": 1,
      "token": "jwt.token.here",
      "email": "awesomeo184@gmail.com",
      "nickname": "awesomeo184",
      "profile_image": null,
      "address": "동대문구 회기동"
    }
  }
}
```

