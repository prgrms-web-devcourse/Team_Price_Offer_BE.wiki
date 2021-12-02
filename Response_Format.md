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
      "profileImage": "profile_image_url",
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
    "profileImage": "profile_image_url",
    "address": "동대문구 회기동"
  }
}
```

카카오 로그인의 경우 `email` 필드는 카카오의 고유 회원 식별 아이디로 대체되며 `address` 필드는 빈 값으로 대체됨

# Single_Artice

```json
{
  "article": {
    "id": 1,
    "author": {
      "id": 1,
      "email": "awesomeo184@gmail.com",
      "appleLevel": 1
      "nickname": "awesomeo184",
      "profileImage": "profile_image_url",
      "address": "동대문구 회기동"
    },
    "title": "article_title",
    "content": "article_content",
    "category": {
      "code": 1,
      "name": "인기매물"
    },
    "tradeStatus": {
      "code": 2,
      "name": "예약중"
    },
    "tradeArea": "동대문구 회기동",
    "tradeMethod": {
      "code": 2,
      "name": "직거래"
    },
    "quantity": 1,
    "price": 20000,
    "mainImageUrl": "main_image_url",
    "createdDate": "2021-12-02 19:19:18",
    "modifiedDate": null
  }
}
```






