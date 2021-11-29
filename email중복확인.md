## Request

### Header
- Content-Type: application/json

### Body
|변수|타입|예시|설명|
|--|--|--|--|
|email|STRING|duplicate@gmail.com|이메일|


## Response

### Header
- Content-Type: application/json

### Body

#### 구조
|변수|타입|설명|
|--|--|--|
|statusCode|INTEGER|상태코드|
|message|STRING|상태메시지|
|data|-|응답 데이터|

#### 예시
|statusCode|message|
|--|--|
|200|"사용 가능한 이메일입니다."|
|200|"이미 존재하는 이메일입니다."|
보류


