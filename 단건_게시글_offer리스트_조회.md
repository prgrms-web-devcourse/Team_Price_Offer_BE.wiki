## Request

* param을 설정하지 않을 경우 가격 내림차순 정렬

query parameter for paging

* page (1부터 시작)
* size (default 20)
* sort (default: price,DESC)

cf. 가능한 sort param
1) 가격 높은 순 : price,DESC  (default)
2) 가격 낮은 순 : price,ASC
3) 시간 최신 순 : createdDate,DESC

### Header
- Content-Type: application/json

### Body
- no needed

## Response

### Header
- Content-Type: application/json

### Body
returns [Offers](./Response_Format#Offers)

#### 예시
|statusCode|message|
|--|--|
|200|"Success"|
|500|"서버에서 내부적으로 에러가 발생했습니다."|
