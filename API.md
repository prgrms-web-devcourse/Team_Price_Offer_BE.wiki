# API version1 문서
### base URI : /api/v1

## 인증 인가
|HTTP 메소드|URI|설명|인증여부|기타|
|--|--|--|--|--|
|POST|/members|[회원가입](./회원가입)|X||
|POST|/members/login|[email로그인](./email로그인)|X||
|POST|/login|[social로그인](./social로그인)|X||
|GET|/members?email={email}|[email중복확인](./email중복확인)|X||
|POST|/members/logout|[로그아웃](./로그아웃)|O||
|DELETE|/members|[회원탈퇴](./회원탈퇴)|O||


## 사용자
|HTTP 메소드|URI|설명|인증여부|기타|
|--|--|--|--|--|
|PUT|/members/me|[개인정보 수정](./개인정보_수정)|O||
|GET|/members/me|[개인정보 조회](./개인정보_조회)|O||
|PATCH|/members/profiles/imageUrls|[프로필 이미지 수정](./프로필_이미지_수정)|O|구현하는 사람이 결정|
|GET|/members/{memberId}/profiles/articles/buys|[사용자가 구매한 게시글 조회(페이징)](.사용자가_구매한_게시글_조회(페이징))|X|삭제 예정|
|GET|/members/{memberId}/profiles/articles/trading|[사용자가 판매중인 게시글 조회(페이징)](.사용자가_판매중인_게시글_조회(페이징))|X||
|GET|/members/{memberId}/profiles/articles/completed|[사용자가 판매완료한 게시글 조회(페이징)](.사용자가_판매완료한_게시글_조회(페이징))|X||
|GET|/members/{memberId}/profiles/articles/likes|[사용자가 찜한 게시글 조회(페이징)](.사용자가_좋아한_게시글_조회(페이징))|O||
|GET|/members/{memberId}/profiles/reviews/buys|[구매 후기 조회(페이징)](./구매_후기_조회)|X||
|GET|/members/{memberId}/profiles/reviews/sells|[판매 후기 조회(페이징)](./판매_후기_조회)|X||

## 게시글
|HTTP 메소드|URI|설명|인증여부|기타|
|--|--|--|--|--|
|POST|/articles|[게시글 작성](./게시글_작성)|O||
|GET|/articles|[전체 게시글 조회(페이징)](./전체_게시글_조회(페이징))|X||
|GET|/articles/{articleId}|[게시글 단건 조회](./게시글_단건_조회)|X||
|GET|/articles/{articleId}/offers|[단건 게시글 offer리스트 조회](./단건_게시글_offer리스트_조회)|X||
|GET|/articles/{articleId}/imageUrls|[단건 게시글 이미지 조회](./단건_게시글_이미지_조회)|X||
|PATCH|/articles/{articleId}/tradeStatus|[상품 판매 상태 변경](./상품_판매_상태_변경)|O||
|PUT|/articles/{articleId}|[게시글 수정](./게시글_수정)|O|보류(구현자가 하기)|
|DELETE|/articles/{articleId}|[게시글 삭제](./게시글_삭제)|O||
|GET|/articles/categories|[모든 카테고리 목록 조회](./모든_카테고리_목록_조회)|X||
|PUT|/articles/{articleId}/like|[게시글 좋아요 상태 변경](./게시글_좋아요_상태_변경)|O||
|POST|/reviews/offers/{offerId}?toMember={memberId}|[사용자 거래후기 추가](./사용자_거래후기_추가)|O||
|POST|/articles/{articleId}/offers|[가격제안](./가격제안)|O||
|PATCH|/articles/offers/{offerId}|[가격채택](./가격채택)|O||
|GET|/articles?categoryId={categoryId}|[특정 카테고리의 전체 게시글 조회(페이징)](./특정_카테고리의_전체_게시글_조회(페이징))|X||

## 쪽지
|HTTP 메소드|URI|설명|인증여부|기타|
|--|--|--|--|--|
|POST|/messages/article/{articleId}|[특정 상품의 거래대상자에게 쪽지보내기](./특정_상품의_거래대상자에게-쪽지보내기)|O||
|GET|/messages/article/{articleId}|[특정 상품 판매자와의 쪽지 조회(페이징)](./특정_상품_거래대상자와의_쪽지_조회(페이징))|O||
|DELETE|/messages/article/{articleId}|[특정 상품 판매자와의 쪽지함 전체 삭제](./특정_사용자와의_쪽지함_전체_삭제)|O||
|GET|/messages|[나의 쪽지함 조회(페이징)](./나의_쪽지함_조회(페이징))|O||

## 검색
|HTTP 메소드|URI|설명|인증여부|기타|
|--|--|--|--|--|
|GET|/search/articles?{query}|[키워드 검색(필터링)](./키워드_검색(필터링))|X||

## 이미지 URL 변환
|HTTP 메소드|URI|설명|인증여부|기타|
|--|--|--|--|--|
|POST|/articles/imageUrls|[상품 이미지 -> URL 변환](./상품이미지URL변환)|X||
|POST|/members/imageUrls|[사용자 프로필 이미지 -> URL 변환](./사용자프로필이미지URL변환)|X||