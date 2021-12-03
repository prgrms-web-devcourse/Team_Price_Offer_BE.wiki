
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
      "nickname": "awesomeo184",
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

# Artice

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
    "modifiedDate": null,
    "likeCounts": 32,
    "liked": false
  }
}
```

비로그인 사용자에 대해서는 `liked`필드가 `false` 로 응답된다.


# Articles

```json
{
  "pageInfo": {
    "currentPage": 1,
    "lastPage": 5,
    "countPerPage": 3,
    "totalSize": 15
  },
  "articles": [
    {
      "id": 1,
      "author": {
        "id": 1,
        "email": "awesomeo184@gmail.com",
        "appleLevel": 1
        "nickname": "awesomeo184",
        "profileImage": "profile_image_url",
        "address": "동대문구 회기동"
      },
      "title": "article_title1",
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
      "modifiedDate": null,
      "likeCounts": 32,
      "liked": false
    },
    {
      "id": 2,
      "author": {
        "id": 1,
        "email": "awesomeo184@gmail.com",
        "appleLevel": 1
        "nickname": "awesomeo184",
        "profileImage": "profile_image_url",
        "address": "동대문구 회기동"
      },
      "title": "article_title2",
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
      "modifiedDate": null,
      "likeCounts": 32,
      "liked": false
    },
    {
      "id": 3,
      "author": {
        "id": 1,
        "email": "awesomeo184@gmail.com",
        "appleLevel": 1
        "nickname": "awesomeo184",
        "profileImage": "profile_image_url",
        "address": "동대문구 회기동"
      },
      "title": "article_title3",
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
      "modifiedDate": null,
      "likeCounts": 32,
      "liked": false
    }
  ]
}
```

# Offer

```json
{
  "offer": {
    "id": 23,
    "offerer": {
      "id": 1,
      "nickname": "awesomeo184",
      "address": "동대문구 회기동"
    },
    "articleId": 2,
    "price": 1500,
    "createdDate": "2021-12-02 19:19:18",
    "isSelected": false
  }
}
```

# Offers

```json
{
  "pageInfo": {
    "currentPage": 0,
    "lastPage": 6,
    "countPerPage": 5,
    "totalSize": 29
  },
  "offers" : [
       {
          "id": 23,
          "offerer": {
              "id": 1,
              "nickname": "awesomeo184",
              "address": "동대문구 회기동"
           },
           "articleId": 2,
           "price": 1500,
           "createdDate": "2021-12-02 19:19:18",
           "isSelected": false
       },
       {
           "id": 24,
           "offerer": {
              "id": 2,
              "nickname": "awesomeo184",
              "address": "동대문구 회기동"
           },
           "articleId": 2,
           "price": 1700,
           "createdDate": "2021-12-03 19:19:18",
           "isSelected": true
       }
   ]
}
```

# Review

```json
{
  "review": {
    "id": 4,
    "reviewer": {
      "id": 1,
      "nickname": "awesomeo184",
      "appleLevel": 1
    },
    "reviewee": {
      "id": 2,
      "nickname": "awesomeT",
      "appleLevel": 1
    }
    "reviewedArticle": {
      "id": 1,
      "title": "exam title"
    },
    "reviewScore": {
      "score": 2,
      "name": "좋아요"
    },
    "content": "쿨거래 조아요"
    "createdDate": "2021-12-02 19:19:18"
  }
}
```


# Reviews

```json
{
  "pageInfo": {
    "currentPage": 1,
    "lastPage": 5,
    "countPerPage": 3,
    "totalSize": 15
  },
  "reviews": [
    {
      "id": 4,
      "reviewer": {
        "id": 1,
        "nickname": "awesomeo184",
        "appleLevel": 1
      },
      "reviewee": {
        "id": 2,
        "nickname": "awesomeT",
        "appleLevel": 1
      }
      "reviewedArticle": {
      "id": 1,
      "title": "exam title"
      },
      "reviewScore": {
      "score": 2,
      "name": "좋아요"
      },
      "content": "쿨거래 조아요"
      "createdDate": "2021-12-02 19:19:18"
    },
    {
      "id": 5,
      "reviewer": {
        "id": 1,
        "nickname": "awesomeo184",
        "appleLevel": 1
      },
      "reviewee": {
        "id": 2,
        "nickname": "awesomeT",
        "appleLevel": 1
      }
      "reviewedArticle": {
      "id": 1,
      "title": "exam title"
      },
      "reviewScore": {
      "score": 2,
      "name": "좋아요"
      },
      "content": "쿨거래 조아요"
      "createdDate": "2021-12-02 19:19:18"
    },
    {
      "id": 6,
      "reviewer": {
        "id": 1,
        "nickname": "awesomeo184",
        "appleLevel": 1
      },
      "reviewee": {
        "id": 2,
        "nickname": "awesomeT",
        "appleLevel": 1
      }
      "reviewedArticle": {
      "id": 1,
      "title": "exam title"
      },
      "reviewScore": {
      "score": 2,
      "name": "좋아요"
      },
      "content": "쿨거래 조아요"
      "createdDate": "2021-12-02 19:19:18"
    },
  ]
}
```

# ArticleCreateResponse


```json
{
    "id" : 12345,     
    "imageUrls" : [
        "http/~~~~~",
        "http/~~~~~",
        "http/~~~~~"
    ],
    "createdDate": "2021-12-02 19:19:18"
}
```

# ArticleImageUrls

```json
{
    "id" : 12345,     
    "imageUrls" : [
        "http/~~~~~",
        "http/~~~~~",
        "http/~~~~~"
    ],
}
```