# API version1 문서
### base URI : /api/v1

## 사용자
|index|HTTP 메소드|URI|설명|
|--|--|--|--|
|[1](./1)|POST|/members/login|로그인|
|[2](./2)|POST|/members/new|회원가입|
|[3](./3)|PUT|/members/logout|로그아웃|
|[4](./4)|DELETE|/members/{memberId}|회원탈퇴|
|[5](./5)|PUT|/members/{memberId}|회원정보 수정|
|[6](./6)|POST|/members/ids|아이디 찾기|
|[7](./7)|POST|/members/passwords|비밀번호 찾기|
|[8](./8)|POST|/members/{memberId}/profiles/articles|사용자가 작성한 게시글 조회|
|[9](./9)|POST|/members/{memberId}/profiles/reviews|사용자 후기 조회|

## 게시글
|index|HTTP 메소드|URI|설명|
|--|--|--|--|
|[1](./1)|POST|/articles|게시글 작성|
|[2](./2)|GET|/articles|전체 게시글 조회(페이징)|
|[3](./3)|GET|/articles/{articleId}|게시글 단건 조회|
|[4](./4)|GET|/articles/{articleId}/imagesUrls|게시글 이미지 조회|
|[5](./5)|GET|/articles/{articleId}/offers|게시글 offer리스트 조회|
|[6](./6)|DELETE|/articles/{articleId}|게시글 삭제|
|[7](./7)|PUT|/articles/{articleId}|게시글 수정|

## 거래 후기
|index|HTTP 메소드|URI|설명|
|--|--|--|--|
|[1](./1)|POST|/members/{memberId}|거래후기 추가|

## 가격제안
|index|HTTP 메소드|URI|설명|
|--|--|--|--|
|[1](./1)|POST|/articles/{articleId}|가격제안|

## 쪽지
|index|HTTP 메소드|URI|설명|
|--|--|--|--|
|[1](./1)|POST|/messages/members/{memberId}|쪽지 추가|
|[2](./2)|GET|/messages/members/{memberId}|쪽지 조회(페이징)|