## Request

### Header
- Content-Type: application/json

### Body
|필드|타입|값|설명|
|--|--|--|--|
|email|STRING|example@gamil.com|이메일|
|password|STRING|example123|비밀번호|

## Response

### Header
- Content-Type: application/json
나중에 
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
|200|"Success"|
|400|"존재하지 않는 email 또는 password입니다."|
|500|"알 수 없는 서버 오류가 발생했습니다."|