# API version1 문서
### base URI : /api/v1

## 인증 인가
|HTTP 메소드|URI|설명|인증여부|
|--|--|--|--|
|POST|/members|[회원가입](./회원가입)|X|
|POST|/members/login|[email로그인](./email로그인)|X|
|POST|/members//login/oauth2/code/kakao|[social로그인](./social로그인)|X|
|GET|/members?email={email}|[email중복확인](./email중복확인)|X|
|POST|/members/logout|[로그아웃](./로그아웃)|O|
|DELETE|/members|[회원탈퇴](./회원탈퇴)|O|


## 사용자
|HTTP 메소드|URI|설명|인증여부|
|--|--|--|--|
|PUT|/members/me|[개인정보 수정](./개인정보_수정)|O|
|GET|/members/me|[개인정보 조회](./개인정보_조회)|O|
|PATCH|/members/profiles/imageUrls|[프로필 이미지 수정](./프로필_이미지_수정)||
|GET|/members/{memberId}/profiles/articles/buys&page=0&size=10&sortBy=createdDate|[사용자가 구매한 게시글 조회(페이징)](.사용자가_구매한_게시글_조회(페이징))|X|
|GET|/members/{memberId}/profiles/articles/sells&page=0&size=10&sortBy=createdDate|[사용자가 판매한 게시글 조회(페이징)](.사용자가_판매한_게시글_조회(페이징))|X|
|GET|/members/{memberId}/profiles/articles/likes&page=0&size=10&sortBy=createdDate|[사용자가 찜한 게시글 조회(페이징)](.사용자가_좋아한_게시글_조회(페이징))|O|
|GET|/members/{memberId}/profiles/reviews|[사용자 거래후기 조회](./사용자_거래후기_조회)||

## 게시글
|HTTP 메소드|URI|설명|인증여부|
|--|--|--|--|
|POST|/articles|[게시글 작성](./게시글_작성)|O|
|GET|/articles&page=0&size=10&sortBy=createdDate|[전체 게시글 조회(페이징)](./전체_게시글_조회(페이징))|X|
|GET|/articles?keyword=macbook&categoryCode=1&tradeMethod=2&priceMin=1000&priceMax=5000&page=0&size=10&sortBy=createdDate|[게시글 검색](./게시글_검색)|X|
|GET|/articles/{articleId}|[게시글 단건 조회](./게시글_단건_조회)|X|
|GET|/articles/{articleId}/offers|[한 게시물에 대한 거래제안 조회](./한_게시물에_대한_거래제안_조회)|X|
|GET|/articles/{articleId}/imageUrls|[한 게시글의 이미지 목록 조회](./한_게시글의_이미지_목록_조회)|X|
|PATCH|/articles/{articleId}/tradeStatus|[상품 판매 상태 변경](./상품_판매_상태_변경)|O|
|PUT|/articles/{articleId}|[게시글 수정](./게시글_수정)|O|
|DELETE|/articles/{articleId}|[게시글 삭제](./게시글_삭제)|O|
|GET|/articles/categories|[모든 카테고리 목록 조회](./모든_카테고리_목록_조회)|X|
|PUT|/articles/{articleId}/like|[게시글 좋아요 상태 변경](./게시글_좋아요_상태_변경)|O|
|POST|/reviews/offers/{offerId}?toMember={memberId}|[사용자 거래후기 추가](./사용자_거래후기_추가)|O|
|POST|/articles/{articleId}/offers|[가격제안](./가격제안)|O|
|PATCH|/articles/{articleId}/offers/{offerId}|[가격채택](./가격채택)|PATCH?|
|GET|/articles?categoryId={categoryId}|[특정 카테고리의 전체 게시글 조회(페이징)](./특정_카테고리의_전체_게시글_조회(페이징))|논의|
|GET|/articles/hot|[실시간 인기 게시글 조회(페이징)](./실시간_인기_게시글_조회(페이징))|논의|


## 쪽지
|HTTP 메소드|URI|설명|인증여부|
|--|--|--|--|
|POST|/messages/articles/{articleId}|[특정 판매자에게 쪽지보내기](./특정_사용자에게_쪽지보내기)||
|GET|/messages/articles/{articleId}|[특정 판매자와의 쪽지 조회(페이징)](./특정_사용자와의_쪽지_조회(페이징))||
|DELETE|/messages/articles/{articleId}|[특정 판매자와의 쪽지함 전체 삭제](./특정_사용자와의_쪽지함_전체_삭제)||
|GET|/messages|[내가보낸 모든 쪽지 목록 조회](./내가보낸_모든_쪽지_목록_조회)||

## 검색
|HTTP 메소드|URI|설명|인증여부|
|--|--|--|--|
|GET|/search/articles/{query}|[키워드 검색(페이징)](./키워드_검색(페이징))||
|GET|/search/articles?minprice={minprice}&maxprice={maxprice}|[가격범위 검색(페이징)](./가격범위_검색(페이징))||
|GET|/search/articles/categories/{categoryId}|[카테고리 검색(페이징)](./카테고리_검색(페이징))||

# Response Format

## Member

```json
{
  "id": 1,
  "token": "jwt.token.here",
  "email": "awesomeo184@gmail.com",
  "appleLevel": 1
  "username": "awesomeo184",
  "profile_image": "profile_image.jpg",
  "address": "동대문구 회기동"
}
```