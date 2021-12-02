# API version1 문서
### base URI : /api/v1

## 인증 인가
|HTTP 메소드|URI|설명|인증여부|
|--|--|--|--|
|POST|/members/email-login|[email로그인](./email로그인)||
|POST|/members/social-login|[social로그인](./social로그인)||
|POST|/members/new/email-validation|[email중복확인](./email중복확인)||
|POST|/members/new/social-validation|[social중복확인](./social중복확인)||
|POST|/members|[회원가입](./회원가입)||
|PUT|/members/logout|[로그아웃](./로그아웃)||
|DELETE|/members/{memberId}|[회원탈퇴](./회원탈퇴)||
|POST|/members/ids|[아이디 찾기](./아이디_찾기)||
|POST|/members/passwords|[비밀번호 변경](./비밀번호_변경)||

## 사용자
|HTTP 메소드|URI|설명|인증여부|
|--|--|--|--|
|PATCH|/members/me|[개인정보 수정](./개인정보_수정)||
|GET|/members/me|[개인정보 조회](./개인정보_조회)||
|PATCH|/members/profiles/image-urls|[프로필 이미지 수정](./프로필_이미지_수정)||
|GET|/members/{memberId}/profiles|[사용자 프로필 조회](./사용자_프로필_조회)||
|GET|/members/{memberId}/profiles/articles/buies|[사용자가 구매한 게시글 조회(페이징)](.사용자가_구매한_게시글_조회(페이징))||
|GET|/members/{memberId}/profiles/articles/sells|[사용자가 판매한 게시글 조회(페이징)](.사용자가_판매한_게시글_조회(페이징))||
|GET|/members/{memberId}/profiles/articles/likes|[사용자가 좋아한 게시글 조회(페이징)](.사용자가_좋아한_게시글_조회(페이징))||
|GET|/members/{memberId}/profiles/reviews|[사용자 거래후기 조회](./사용자_거래후기_조회)||
|POST|/members/{memberId}/profiles/reviews|[사용자 거래후기 추가](./사용자_거래후기_추가)||

## 게시글
|HTTP 메소드|URI|설명|인증여부|
|--|--|--|--|
|POST|/articles|[게시글 작성](./게시글_작성)||
|GET|/articles|[전체 게시글 조회(페이징)](./전체_게시글_조회(페이징))||
|GET|/articles?categoryId={categoryId}|[특정 카테고리의 전체 게시글 조회(페이징)](./특정_카테고리의_전체_게시글_조회(페이징))||
|GET|/articles/hot|[실시간 인기 게시글 조회(페이징)](./실시간_인기_게시글_조회(페이징))||
|GET|/articles/{articleId}|[게시글 단건 조회](./게시글_단건_조회)||
|GET|/articles/{articleId}/image-urls|[단건 게시글 이미지 조회](./단건_게시글_이미지_조회)||
|GET|/articles/{articleId}/offers|[단건 게시글 offer리스트 조회](./단건_게시글_offer리스트_조회)||
|POST|/articles/{articleId}/offers|[가격제안](./가격제안)||
|PATCH|/articles/{articleId}/offers/{offerId}|[가격채택](./가격채택)||
|PATCH|/articles/{articleId}/trade-status/{trade-status}|[판매 상태 변경](./판매_상태_변경)||
|DELETE|/articles/{articleId}|[게시글 삭제](./게시글_삭제)||
|PUT|/articles/{articleId}|[게시글 수정](./게시글_수정)||
|GET|/articles/categories|[모든 카테고리 목록 조회](./모든_카테고리_목록_조회)||
|POST|/articles/{articleId}/like-articles|[게시글 좋아요](./게시글_좋아요)||
|DELETE|/articles/{articleId}/like-articles|[게시글 좋아요 취소](./게시글_좋아요_취소)||

## 쪽지
|HTTP 메소드|URI|설명|인증여부|
|--|--|--|--|
|POST|/messages?memberId={memberId}&articleId={articleId}|[특정 사용자에게 쪽지보내기](./특정_사용자에게_쪽지보내기)||
|GET|/messages?memberId={memberId}&articleId={articleId}|[특정 사용자와의 쪽지 조회(페이징)](./특정_사용자와의_쪽지_조회(페이징))||
|DELETE|/messages?memberId={memberId}&articleId={articleId}|[특정 사용자와의 쪽지함 전체 삭제](./특정_사용자와의_쪽지함_전체_삭제)||
|GET|/messages|[내가보낸 모든 쪽지 목록 조회](./내가보낸_모든_쪽지_목록_조회)||

## 검색
|HTTP 메소드|URI|설명|인증여부|
|--|--|--|--|
|GET|/search/articles/{query}|[키워드 검색(페이징)](./키워드_검색(페이징))||
|GET|/search/articles?minprice={minprice}&maxprice={maxprice}|[가격범위 검색(페이징)](./가격범위_검색(페이징))||
|GET|/search/articles/categories/{categoryId}|[카테고리 검색(페이징)](./카테고리_검색(페이징))||