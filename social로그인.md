## Request

no need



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
      "email": "kakao_unique_profile_id",
      "nickname": "kakao_nickname",
      "profile_image": "kakao_profile.jpg",
      "address": ""
    }
  }
}
```