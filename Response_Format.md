#

모든 응답 헤더는 `Content-Type: application-json`을 포함한다.

인증이 요구되는 end point에 대한 응답은 `token: jwt.token.here`을 포함한다.

모든 응답 메시지는 다음과 같이 code, message, data 필드를 가진다.

```json
{
  "code": 200,
  "message": "Success",
  "data": {
    "member": {
      "id": 1,
      "token": "jwt.token.here",
      "email": "awesomeo184@gmail.com",
      "appleLevel": 1
      "username": "awesomeo184",
      "profile_image": "profile_image.jpg",
      "address": "동대문구 회기동"
    }
  }
}
```


# Member

```json
{
  "member": {
    "id": 1,
    "token": "jwt.token.here",
    "email": "awesomeo184@gmail.com",
    "appleLevel": 1
    "nickname": "awesomeo184",
    "profile_image": "profile_image.jpg",
    "address": "동대문구 회기동"
  }
}
```

카카오 로그인의 경우 `email` 필드는 카카오의 고유 회원 식별 아이디로 대체되며 `address` 필드는 빈 값으로 대체됨


