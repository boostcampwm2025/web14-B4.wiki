# 공통 요청 및 에러 메시지 포맷

## 공통 응답

```jsx
{
  "success": boolean,         // true: 성공, false: 실패
  "message": string,          // 사용자/개발자용 메시지
  "errorCode": string|null,   // 실패시 에러 코드 문자열(비지니스 오류 식별용), 성공이면 null
  "data": any|null            // 성공시 응답 payload / 실패시 null
}
```

**설계 포인트**
- 서버의 모든 API 응답은 단일 포멧으로 통일하여 클라이언트가 일관된 방식으로 처리할 수 있도록 설계
- NestJS의 Interceptor/Filter를 활용하여, 서버에서 생성된 모든 응답을 공통 포맷으로 래핑한 뒤 클라이언트로 반환
- 도메인별로 처리 결과가 다르더라도, 클라이언트에서 공통 필드로 응답 상태 식별 가능
- 일관성 있는 응답 데이터 포멧을 사용하여 유지보수성과 확장성을 높임

## 응답 예외 처리 / 응답 에러 메세지
- HTTP 상태 코드만으로는 표현할 수 없는 비지니스 오류를 식별하기 위한 비지니스 오류 코드 정의

```jsx
export const ERROR_MESSAGES = {
  // 공통
  API_NOT_FOUND: {
    errorCode: 'API_NOT_FOUND',
    status: 404,
    message: '요청한 API 엔드포인트를 찾을 수 없습니다.',
  },
  INTERNAL_SERVER_ERROR: {
    errorCode: 'INTERNAL_SERVER_ERROR',
    status: 500,
    message: '서버 내부 처리 중 예상치 못한 오류가 발생했습니다.',
  },
  VALIDATION_FAILED: {
    // 사용자 입력 자체가 API 요청 규격을 벗어난 경우 (유효하지 않은 body) (ValidationPipe)
    errorCode: 'VALIDATION_FAILED',
    status: 400,
    message: '요청 데이터 형식이 올바르지 않습니다.',
  },
  
  // DB관련 오류
  // 테이블에서 말하기 연습 관련 데이터를 찾을 수 없는경우
  MAIN_QUIZ_NOT_FOUND: {
    errorCode: 'MAIN_QUIZ_NOT_FOUND',
    status: 404,
    message: '해당 말하기 연습을 찾을 수 없습니다.',
  },
  SOLVED_QUIZ_NOT_FOUND: {
    errorCode: 'SOLVED_QUIZ_NOT_FOUND',
    status: 404,
    message: '해당 말하기 연습 결과 기록을 찾을 수 없습니다.',
  },
  SOLVED_QUIZ_MAIN_QUIZ_MISMATCH: {
    // 무결성 검증
    errorCode: 'SOLVED_QUIZ_MAIN_QUIZ_MISMATCH',
    status: 400,
    message: '해당 말하기 연습과 결과 기록이 일치하지 않습니다.',
  },
};
```

---

# 🎤 speeches

## `POST /speeches/stt`
- 개요: 녹음 파일을 STT 변환하여, Text로 반환받는다

<details><summary>상세 내용</summary>

# 1. Request

### 요청 URL

- `POST` : `/speeches/stt`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | `multipart/form-data` |

### Request Body (multipart/form-data)

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `mainQuizId` | string | O | STT 대상이 되는 메인 퀴즈 ID |
| `audio` | file | O | 음성 답변 파일 |

**Field 상세 설명**

`mainQuizId`

- 타입: `string`
- 숫자 값이지만 `multipart/form-data` 특성상 문자열로 전달됨

예시:

```
123
```

---

`audio`

- 타입: `file`
- 설명:
    - 사용자의 음성 답변 파일
    - `multipart/form-data`의 파일 파트로 전송됨
- 제약 조건:
    - MIME 타입: `audio/*`
    - 허용 예: `audio/webm`, `audio/wav`, `audio/mpeg`
    - 최대 길이: (예: 3분 이내)

**Raw HTTP Request 예시**

- 예시
    
    ```bash
    POST /speeches/stt HTTP/1.1
    Host: api.example.com
    Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryABC123
    
    ------WebKitFormBoundaryABC123
    Content-Disposition: form-data; name="mainQuizId"
    
    123
    ------WebKitFormBoundaryABC123
    Content-Disposition: form-data; name="audio"; filename="audio.webm"
    Content-Type: audio/webm
    
    (binary audio data)
    ------WebKitFormBoundaryABC123--
    
    ```
    

---

# 2. Response

### Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| solvedQuizId | number | 저장된 녹음 텍스트를 가진 Record의 id |
| text | string | 변환된 텍스트 |

---

### 정상 응답 (200)

```json
{
	  "solvedQuizId": 1,
	  "text": "안녕하세요. 음성 인식 테스트입니다."
}
```

---

## 에러 케이스

다음의 경우 서버는 `500` 을 반환합니다.
(현재는 400 번대 에러 미구현 상태)

**400**

- 요청에 음성 파일이 포함되지 않은 경우
- 업로드된 파일의 MIME 타입이 허용된 음성 형식(`audio/*`)이 아닌 경우
- 음성 파일의 길이가 허용된 최대 길이를 초과한 경우

**500** 

- 음성 파일 변환 과정에서 오류가 발생한 경우
- 음성 인식(STT) 처리 중 외부 서비스 오류 또는 내부 처리 실패가 발생한 경우
</details>

## `PATCH /speeches/{mainQuizId}`
- 개요: 유저가 수정한 녹음 텍스트를 서버에 저장한다

<details><summary>상세 내용</summary>

# 1. Request

### 요청 URL

- `PATCH` : `/speeches/{mainQuizId}`

---

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | `application/json` |

---

## Request Body

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| speechText | string | O | 사용자가 답변했거나 수정한 텍스트 |
| solvedQuizId | number | O | 수정할 녹음 텍스트 Record Id. 
`/speeches/stt` 에서 새롭게 생성된 solved_quiz_id로, 응답으로 반환된 값이다. |

---

### 요청 예시

```
POST /speeches/1 HTTP/1.1
Content-Type: application/json

{
  "solvedQuizId": 1,
  "speechText": "사용자가 답변한 텍스트 혹은 수정한 텍스트"
}
```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| mainQuizId | number | 메인 퀴즈 ID |
| solvedQuizId | number | 수정 대상이 되는 풀이 퀴즈 ID |
| speechText | string | 수정 후 저장된 답변 텍스트 |

---

## 정상 응답 (200)

```json
{
  "mainQuizId": 1,
  "solvedQuizId": 1,
  "speechText": "수정된 텍스트"
}
```

---

## 에러 케이스

### 404 Not Found

- `mainQuizId`가 존재하지 않는 경우
- `mainQuizId`가 숫자가 아닌 경우
- `solvedQuizId`가 존재하지 않는 경우
- `solvedQuizId`가 숫자가 아닌 경우

```json
{
  "message": "해당 퀴즈 정보를 찾을 수 없습니다."
}
```

</details>

## `GET /speeches/{mainQuizId}`
- 개요: 해당 퀴즈에서 유저가 답변한 모든 녹음 텍스트 리스트 반환한다

<details><summary>상세 내용</summary>

- 설명: 사용자가 자신이 특정 질문에 대해, 답변한 음성 텍스트를 모두 조회한다
- 동일한 문제를 여러번 풀 수 있으므로, 데이터를 목록으로 제공합니다
- 인증: 해당 사용자 정보를 식별하기 위한 쿠키/토큰 이 필요하다 (현재 구현 x)

# 1. Request

### 요청 URL

- `GET` : `/speeches/{mainQuizId}`

---

# 2. Respose

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| mainQuizId | number | 퀴즈 id |
| 푼 퀴즈 정보 | Object[] | … |
|  |  |  |

---

## 정상 응답 (200)

```json
{
"mainQuizId": 1,
"speeches": [
	  {
		  "solvedQuizId": 1,
		  "speechText": "과거에 답변한 텍스트",
		  "createdAt": "2026-01-06-시간"
	  },
	  {
		  "solvedQuizId": 2,
		  "speechText": "오늘 답변한 텍스트",
		  "createdAt": "2026-01-07-시간"
	  }
  ]
}
```

---

## 에러 케이스

- 404: quizId 가 없거나 숫자가 아닌 경우

</details>


## `POST /speeches/text/{mainQuizId}`
- 개요: 말하기 연습에 대해 텍스트로 답변한 내용을 저장한다.

<details><summary>상세 내용</summary>
# 설명

- 사용자가 말하기 연습 화면에서 텍스트로 답변을 제출하면, 해당 내용을 TB_SOLVED_QUIZ speech_text 컬럼에 저장한다.
- `mainQuizId`는 라우트 파라미터로 전달받고, 사용자(`userId`)와 함께 SolvedQuiz 레코드를 생성(insert) 한다.

---

# 1. Request

### 요청 URL

- `POST` : `/speeches/text/{mainQuizId}`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | `application/json` |

---

## Path Parameter

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| mainQuizId | number | Y | 말하기 퀴즈 ID |

---

## Request Body

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| speechText | string | Y | 사용자가 입력한 텍스트 답변 |

### 요청 예시

```json
{
  "speechText":"HTTP와 HTTPS의 차이를 이렇게 설명할 수 있습니다..."
}
```

---

# 2. Response

### data (성공 시)

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| mainQuizId | number | 말하기 퀴즈 ID |
| solvedQuizId | number | 생성한 푼 퀴즈 ID |

---

## 정상 응답 (201)

```json
{
  "success":true,
  "message":"성공적으로 처리했습니다.",
  "errorCode":null,
  "data":{
    "mainQuizId":1
    "solvedQuizId":1
  }
}
```

---

## 에러 케이스

### mainQuiz가 존재하지 않는 경우

```json
{
  "success":false,
  "message":"해당 말하기 연습을 찾을 수 없습니다.",
  "errorCode":"MAIN_QUIZ_NOT_FOUND",
  "data":null
}
```

### speechText 길이가 50자 이하인 경우

```json
{
  "success":false,
  "message":"답변이 너무 짧습니다. 50자 이상 답변해주세요.",
  "errorCode":"ANSWER_TOO_SHORT",
  "data":null
}
```

### speechText 길이가 1500자 이상 경우

```json
{
  "success":false,
  "message":"답변이 너무 깁니다. 1500자 이하로 답변해주세요.",
  "errorCode":"ANSWER_TOO_LONG",
  "data":null
}
```

### userId가 존재하지 않는 경우

```json
{
  "success":false,
  "message":"해당 유저를 찾을 수 없습니다.",
  "errorCode":"USER_NOT_FOUND",
  "data":null
}
```
</details>

---

# ❔ quizzes

## `GET /quizzes`
- 개요: 서버에 저장된 퀴즈 전체 목록을 조회한다. 필요에 따라 분야와 난이도를 기준으로 데이터를 필터링 할 수 있다. 

<details><summary>상세 내용</summary>

# 설명

- 서버에 저장된 퀴즈 전체 목록을 조회한다.
- 필요에 따라 분야와 난이도를 기준으로 데이터를 필터링할 수 있다.

# 1. Request

### 요청 URL

- `GET /quizzes`

### 퀴즈 필터링 요청 파라미터

| 파라미터명 | 타입 | 설명 |
| --- | --- | --- |
| category | String | `운영체제`, `네트워크`, `자료구조`  |
| difficulty | String | `상`, `중`, `하` |

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | `application/json` |
|  |  |

---

### 요청 예시

```bash
# 1. 전체 조회 (필터 없음)
GET /quizzes HTTP/1.1

# 2. 특정 카테고리만 조회
GET /quizzes?category=운영체제 HTTP/1.1

# 3. 특정 난이도만 조회
GET /quizzes?difficulty=상 HTTP/1.1

# 4. 카테고리와 난이도 동시 필터링
GET /quizzes?category=운영체제&difficulty=상 HTTP/1.1
```

---

# 2. Respose

서버가 보내주는 데이터는 `MainQuizEntity` 구조와 일치하는 JSON 배열 형태입니다. 

---

## 정상 응답 (200)

```json
[
  {
    "id": 1,
    "title": "프로세스와 스레드의 차이",
    "content": "프로세스와 스레드의 결정적인 차이는 무엇일까요?",
    "hint": "메모리 공유 여부를 생각해보세요.",
    "difficultyLevel": "중",
    "category": {
      "id": 1,
      "name": "운영체제"
    }
  },
  {
    "id": 2,
			...
  },
  {
    "id": 3,
			...
  }
  ... 전체 퀴즈 목
]
```

---

## 에러 케이스

**500 Internal Server Error** 

클라이언트의 요청을 정상적이었으나 서버 내부 사정으로 인해 데이터를 처리할 수 없을 때 발생한다.

- 데이터베이스 연결 실패: 서버가 데이터베이스에 접속을 시도했으나 연결이 끊어진 경우
- 쿼리 실행 오류: 서버가 데이터베이스에 접속을 시도했으나 네트워크 문제나 인증 오류 등으로 연결이 끊어진 경우
- 서버 로직 예외: 서버 내부 코드 실행 중 예상치 못한 버그가 발생하여 요청 처리가 중단된 경우

</details>

## `GET /quizzes/categories`  
- 개요 : 전체 카테고리를 조회한다.

<details><summary>상세 내용</summary>

# 설명

- 전체 카테고리 조회

# 1. Request

### 요청 URL

- `GET` : `/categories`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | `application/json` |

---

## Request Body (필요 시)

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
|  |  |  |  |

### 요청 예시

```bash
GET /quizzes/categories
```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| quizCategoryId | number | 퀴즈 카테고리 ID |
| name | string | 카테고리명 |

---

## 정상 응답 (200)

```json
{
    "success": true,
    "message": "성공적으로 처리되었습니다.",
    "errorCode": null,
    "data": [
        {
            "quizCategoryId": "1",
            "name": "네트워크"
        },
        {
            "quizCategoryId": "2",
            "name": "운영체제"
        },
        {
            "quizCategoryId": "3",
            "name": "데이터베이스"
        },
        {
            "quizCategoryId": "4",
            "name": "컴퓨터구조"
        },
        {
            "quizCategoryId": "5",
            "name": "자료구조"
        }
    ]
}
```
</details>

## `GET /quizzes/{mainQuizId}/checklist`
- 개요: 각 퀴즈별 체크리스트를 조회한다

<details><summary>상세 내용</summary>

# 설명

- 사용자가 퀴즈에 답변을 진행한 뒤, 
해당 퀴즈에 대한 체크리스트 목록을 조회한다.

# 1. Request

### 요청 URL

- `GET` : `/quizzes/{mainQuizId}/checklist`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | `application/json` |
| main_quiz_id | 말하기 퀴즈 ID |

---

## Request Body (필요 시)

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| - | - | - | - |

### 요청 예시

```bash
none
```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| mainQuizId | number | 말하기 퀴즈 ID |
| title | string | 퀴즈 제목 |
| content | string | 퀴즈 내용 |
| difficultyLevel | string | 난이도 |
| **checklist** | 배열로 반환 | 체크리스트 목록(order 순서로 정렬) |
| checklistItemId | number | 체크리스트 항목 ID |
| content | string | 체크리스트 내용 |

---

## 정상 응답 (200)

```json
{
	"success": true,
	"message": "성공했습니다.",
	"errorCode": null,
	"data" : {
	  "mainQuizId" : 1,
	  "title" : "TCP vs UDP 프로토콜 비교",
	  "content" : "TCP와 UDP의 차이점을 설명하고, 각각 어떤 상황에서 사용되는지 실제 예시와 함께 서술하세요.",
	  "difficultyLevel" : "상",
	  "checklist" : [
		  {
			  "checklistItemId" : 1,
			  "content" : "TCP는 연결 지향(Connection-oriented) 프로토콜임을 설명했는가?"
			 },
			 {
			  "checklistItemId" : 2,
			  "content" : "UDP는 비연결성(Connectionless) 프로토콜임을 설명했는가?"
			 },
			 {
			  "checklistItemId" : 3,
			  "content" : "TCP의 신뢰성 보장 메커니즘(재전송, 흐름제어 등)을 언급했는가?"
			 },
			 {
			  "checklistItemId" : 4,
			  "content" : "UDP의 빠른 전송 속도와 오버헤드가 적다는 특징을 설명했는가?"
			 },
			 {
			  "checklistItemId" : 5,
			  "content" : "TCP 사용 사례(HTTP, FTP, 이메일 등)를 구체적으로 제시했는가?"
			 },
			 {
			  "checklistItemId" : 6,
			  "content" : "UDP 사용 사례(스트리밍, DNS, 실시간 게임 등)를 구체적으로 제시했는가?"
			 }
	  ]
	}
}
```

---

## 에러 케이스

### mainQuizId에 대한 퀴즈가 존재하지 않는 경우

```jsx
{
    "message": "해당 퀴즈를 찾을 수 없습니다.",
    "error": "Not Found",
    "statusCode": 404
}
```

### 퀴즈에 대한 체크리스트가 존재하지 않는 경우

```jsx
{
    "message": "해당 퀴즈에 대한 체크리스트가 존재하지 않습니다.",
    "error": "Not Found",
    "statusCode": 404
}
```
</details>

## `GET /quizzes/aggregations`

- 개요: 카테고리별 퀴즈 갯수 조회한다.


<details><summary>상세 내용</summary>

## 설명

- 카테고리별 퀴즈 갯수 조회

# 1. Request

## 요청 URL

- `GET` : `/aggregations`

## 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | application/json |

---

## Path Parameter

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| difficulty | string | N | 난이도(상,중,하) |

### 요청 예시

```bash
GET /quizzes/aggregations?difficulty=상
```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| categories |  | 카테고리별 퀴즈 갯수 리스트 |
| name | string | 카테고리명 |
| count | number | 퀴즈 갯수 |

---

## 정상 응답 (200)

```json
{
    "success": true,
    "message": "성공적으로 처리되었습니다.",
    "errorCode": null,
    "data": {
        "categories": [
            {
                "name": "데이터베이스",
                "count": 12
            },
            {
                "name": "네트워크",
                "count": 15
            },
            {
                "name": "운영체제",
                "count": 12
            },
            {
                "name": "자료구조",
                "count": 3
            },
            {
                "name": "컴퓨터구조",
                "count": 4
            }
        ],
        "total": 46
    }
}
```

---

## 에러 케이스

### 파라미터 입력 오류

```json
{
    "success": false,
    "message": "요청 데이터 형식이 올바르지 않습니다.",
    "errorCode": "VALIDATION_FAILED",
    "data": [
        "difficulty must be one of the following values: 상, 중, 하"
    ]
}
```
</details>

## `GET /quizzes/{mainQuizId}`

- 개요: 메인 퀴즈의 상세 정보를 조회한다.  

<details><summary>상세 내용</summary>

# 설명

- 특정 퀴즈의 상세 정보를 조회하는 API입니다.
- 인증 없이 누구나 사용할 수 있는 공개 API입니다.

# 1. Request

### 요청 URL

- `GET` : `/quizzes/:id`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| - | 인증 불필요 (Public) |

### Path Parameters

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| id | number | O | 조회할 메인 퀴즈 ID |

---

## Request Body (필요 시)

- 없음

### 요청 예시

```bash
curl -X GET "https://api.example.com/quizzes/1"
```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| mainQuizId | number | 메인 퀴즈 ID |
| title | string | 퀴즈 제목 |
| content | string | 퀴즈 내용 |
| hint | string | null | 퀴즈 힌트 |
| difficultyLevel | string | 난이도 (`상` / `중` / `하`) |
| quizCategory | object | 카테고리 정보 |
| quizCategory.quizCategoryId | number | 카테고리 ID |
| quizCategory.name | string | 카테고리 이름 |
| checklistItems | array | 체크리스트 항목 목록 |

---

## 정상 응답 (200)

```json
{
  "mainQuizId": 1,
  "title": "TCP 3-way handshake에 대해 설명하세요",
  "content": "TCP 연결 수립 과정인 3-way handshake의 각 단계를 설명하세요.",
  "hint": "SYN, SYN-ACK, ACK 순서를 생각해보세요.",
  "difficultyLevel": "중",
  "quizCategory": {
    "quizCategoryId": 1,
    "name": "네트워크"
  },
  "checklistItems": [
    {
      "checklistItemId": 1,
      "content": "SYN 패킷의 역할을 설명했는가",
      "sortOrder": 1
    },
    {
      "checklistItemId": 2,
      "content": "ACK 패킷의 역할을 설명했는가",
      "sortOrder": 2
    }
  ]
}

```

---

## 에러 케이스

| HTTP 상태 코드 | 에러 메시지 | 설명 |
| --- | --- | --- |
| 400 | Validation failed (numeric string is expected) | `id`가 숫자가 아닌 경우 (`ParseIntPipe`) |
| 404 | 퀴즈를 찾을 수 없습니다. | 해당 ID의 퀴즈가 존재하지 않는 경우 |

</details> 

## `GET /quizzes/{mainQuizId}/multiple-choices`
- 개요: 말하기 퀴즈와 연관된 객관식 퀴즈 내용을 조회한다.

<details><summary>상세 내용</summary>

# 설명

- `mainQuizId`(말하기 퀴즈 ID)와 연관된 객관식 퀴즈 목록(`tb_multiple_choice`)과 각 객관식 퀴즈의 선택지 목록(`tb_multiple_choice_option`)을 조회한다.
- 프론트에서 선택 즉시 정답/오답을 표시할 수 있도록, 각 선택지에 `isCorrect` 값을 포함한다.

---

# 1. Request

### 요청 URL

- `GET` : `/quizzes/{mainQuizId}/multiple-choices`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | `application/json` |

---

## Path Parameter

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| mainQuizId | number | Y | 말하기 퀴즈 ID |

### 요청 예시

```bash
GET /quizzes/1/multiple-choices
```

---

# 2. Response

### data (성공 시)

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| mainQuizId | number | 요청한 말하기 퀴즈 ID |
| totalCount | number | 객관식 퀴즈 개수 |
| multipleChoices | MultipleChoice[] | 객관식 퀴즈 목록 |

## MultipleChoice

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| multipleChoiceId | number | 객관식 퀴즈 ID |
| content | string | 객관식 퀴즈 내용 |
| options | MultipleChoiceOption[] | 선택지 목록 |

## MultipleChoiceOption

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| multipleQuizOptionId | number | 선택지 ID |
| option | string | 선택지 내용 |
| isCorrect | boolean | 정답 여부 |
| explanation | string | null | 선택지 설명 |

---

## 정상 응답 (200)

```json
{
  "success": true,
  "message": "성공적으로 처리되었습니다.",
  "errorCode": null,
  "data": {
    "mainQuizId": 1,
    "totalCount": 2,
    "multipleChoices": [
      {
        "multipleChoiceId": 10,
        "content": "프로세스와 스레드의 차이로 가장 적절한 것은?",
        "options": [
          {
            "multipleQuizOptionId": 100,
            "option": "프로세스는 독립된 메모리 공간을 가지며, 스레드는 같은 프로세스의 자원을 공유한다.",
            "isCorrect": true,
            "explanation": null
          },
          {
            "multipleQuizOptionId": 101,
            "option": "프로세스와 스레드는 모두 독립된 메모리 공간을 가진다.",
            "isCorrect": false,
            "explanation": null
          },
          {
            "multipleQuizOptionId": 102,
            "option": "스레드는 독립된 메모리 공간을 가지며, 프로세스는 자원을 공유한다.",
            "isCorrect": false,
            "explanation": null
          },
          {
            "multipleQuizOptionId": 103,
            "option": "프로세스와 스레드는 컨텍스트 스위칭 비용이 발생하지 않는다.",
            "isCorrect": false,
            "explanation": null
          }
        ]
      },
      {
        "multipleChoiceId": 11,
        "content": "컨텍스트 스위칭 시 저장되는 정보로 가장 적절한 것은?",
        "options": [
          {
            "multipleQuizOptionId": 110,
            "option": "CPU 레지스터와 프로그램 카운터",
            "isCorrect": true,
            "explanation": null
          },
          {
            "multipleQuizOptionId": 111,
            "option": "하드디스크의 파일 블록",
            "isCorrect": false,
            "explanation": null
          },
          {
            "multipleQuizOptionId": 112,
            "option": "네트워크 패킷 큐",
            "isCorrect": false,
            "explanation": null
          },
          {
            "multipleQuizOptionId": 113,
            "option": "파일 시스템의 inode",
            "isCorrect": false,
            "explanation": null
          }
        ]
      }
    ]
  }
}
```

### 객관식 퀴즈가 존재하지 않는 경우 - 빈 배열로 정상 응답

```json
{
  "success": true,
  "message": "성공적으로 처리되었습니다.",
  "errorCode": null,
  "data": {
    "mainQuizId": 1,
    "multipleChoices": []
  }
}
```

---

## 에러 케이스

### mainQuiz가 존재하지 않는 경우

```json
{
  "success": false,
  "message": "해당 말하기 연습을 찾을 수 없습니다.",
  "errorCode": "MAIN_QUIZ_NOT_FOUND",
  "data": null
}
```

---

## 정렬 기준

- `multipleChoices`: `multipleChoiceId` 오름차순
- `options`: `multipleQuizOptionId` 오름차순
</details>

---

# 👤 users

## `POST /users/solved-quizzes`
- 개요: 사용자가 작성한 나의 답변 및 체크리스트, 이해도 저장

<details><summary>상세 내용</summary>

# 설명

- 사용자가 말하기 퀴즈를 진행 후, 나의 답변 및 이해도, 체크리스트에서 체크한 항목들에 대한 데이터를 저장한다.

# 1. Request

### 요청 URL

- `POST` : `/users/solved-quizzes`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | `application/json` |

---

## Request Body (필요 시)

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| mainQuizId | number | Y | 말하기 퀴즈 ID |
| solvedQuizId | number | Y | 푼 퀴즈 ID |
| speechText | string | Y | 나의 답변 |
| comprehensionLevel | ComprehensionLevel | Y | `HIGH`, `LOW`, `NORMAL` 중 선택 |
| checklistItemId | number | Y | 체크리스트 항목 ID |
| isChecked | boolean | Y | 체크 여부 |

### 요청 예시

```bash
{
		"mainQuizId" : 1,
    "solvedQuizId": 9,
    "speechText" : "수정된 답변",
    "comprehensionLevel" : "HIGH",
    "checklistItems": [
        {
            "checklistItemId": 1,
            "isChecked": false
        },
        {
            "checklistItemId": 2,
            "isChecked": false
        },
        {
            "checklistItemId": 3,
            "isChecked": false
        },
        {
            "checklistItemId": 4,
            "isChecked": true
        },
        {
            "checklistItemId": 5,
            "isChecked": false
        },
        {
            "checklistItemId": 6,
            "isChecked": true
        }
    ]
}
```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| mainQuizId | number | 저장된 퀴즈 ID |
| solvedQuizId | number | 저장된 푼 퀴즈 ID |

---

## 정상 응답 (200)

```json
{
    "success": true,
    "message": "성공적으로 처리되었습니다.",
    "errorCode": null,
    "data": {
        "mainQuizId": "1",
        "solvedQuizId": "9"
    }
}
```

---

## 에러 케이스

### 퀴즈가 존재하지 않는 경우

```jsx
{
    "message": "해당 퀴즈를 찾을 수 없습니다.",
    "error": "Not Found",
    "statusCode": 404
}
```

### 이해도 타입 불일치

```json
{
    "success": false,
    "message": "요청 데이터 형식이 올바르지 않습니다.",
    "errorCode": "VALIDATION_FAILED",
    "data": [
        "comprehensionLevel must be one of the following values: HIGH, NORMAL, LOW"
    ]
}
```
</details>

## `POST /users/importance`
- 개요: 사용자가 선택한 중요도 내용 저장

<details><summary>상세 내용</summary>

# 설명

- 사용자가 피드백 화면에서 중요도를 선택하면, 해당 값을 TB_SOLVED_QUIZ importance 컬럼에 저장한다.
- `mainQuizId`, `solvedQuizId`는 체크리스트 화면에서 라우트 파라미터로 넘겨받는다.

---

# 1. Request

### 요청 URL

- `POST` : `/users/importance`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | `application/json` |

---

## Request Body

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| mainQuizId | number | Y | 말하기 퀴즈 ID |
| solvedQuizId | number | Y | 사용자가 푼 퀴즈(답변) ID |
| importance | string | Y | 중요도 (`LOW` | `NORMAL` | `HIGH`) |

### 요청 예시

```bash
{
  "mainQuizId": 1,
  "solvedQuizId": 3,
  "importance":"HIGH"
}
```

---

# 2. Response

### data (성공 시)

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| solvedQuizId | number | 저장된 solvedQuizId |
| importance | string | 저장된 중요도 |

---

## 정상 응답 (200)

```json
{
  "success":true,
  "message":"성공했습니다.",
  "errorCode":null,
  "data":{
    "solvedQuizId":3,
    "importance":"HIGH"
  }
}
```

---

## 에러 케이스

### solvedQuiz가 존재하지 않는 경우

```json
{
  "success":false,
  "message":"해당 말하기 연습 결과 기록을 찾을 수 없습니다.",
  "errorCode":"SOLVED_QUIZ_NOT_FOUND",
  "data":null
}

```

### mainQuiz가 존재하지 않는 경우

```json
{
  "success":false,
  "message":"해당 말하기 연습을 찾을 수 없습니다.",
  "errorCode":"MAIN_QUIZ_NOT_FOUND",
  "data":null
}
```

### importance 값이 잘못된 경우 (enum 불일치)

```json
// Bad Request

{
  "success":false,
  "message":"중요도 값이 올바르지 않습니다.",
  "errorCode":"HTTP_400",
  "data":null
}
```

### solvedQuizId와 mainQuizId 매칭이 안 되는 경우 (무결성 검증)

```json
{
  "success":false,
  "message":"해당 말하기 연습과 결과 기록이 일치하지 않습니다.",
  "errorCode":"SOLVED_QUIZ_MAIN_QUIZ_MISMATCH",
  "data":null
}
```
</details>

## `GET /users/solved-quizzes/importance`
- 개요: 현재 사용자가 푼 solved-quizzes를 조회한다

<details><summary>상세 내용</summary>

# 설명

- 현재 사용자가 푼 solved-quizzes를 조회한다

# 1. Request

### 요청 URL

- `GET` : `users/solved-quizzes/importance`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | `application/json` |

---

# 2. Respose

## Response Body

**전체 구조**

```python
Response
 └─ data
     ├─ high    → SolvedQuizSummary[]
     ├─ normal  → SolvedQuizSummary[]
     └─ low     → SolvedQuizSummary[]
```

**필드 설명**

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| success | boolean | API 요청 성공 여부 |
| message | string | 처리 결과 메시지 |
| errorCode | string | null | 에러 코드. 성공 시 `null` |
| data | object | 중요도별 퀴즈 결과 묶음 |
| data.high | SolvedQuizSummary[] | 중요도 `high` 퀴즈 목록 |
| data.normal | SolvedQuizSummary[] | 중요도 `normal` 퀴즈 목록 |
| data.low | SolvedQuizSummary[] | 중요도 `low` 퀴즈 목록 |

**SolvedQuizSummary**

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| solvedQuizId | number | 사용자가 푼 퀴즈 고유 ID |
| category | string | 퀴즈 카테고리 이름 |
| mainQuizId | number | 원본 메인 퀴즈 ID |
| mainQuizTitle | string | 메인 퀴즈 제목 |
| createdAt | string (ISO-8601) | 퀴즈를 푼 시각 (UTC) |

---

## 정상 응답 (200)

```json
{
  "success":true,
  "message":"성공했습니다.",
  "errorCode":null,
  "data":{
	  "high": [
	    {
	      "solvedQuizId": 1,
	      "category": "네트워크",
	      "mainQuizId": 2,
	      "mainQuizTitle": "TCP 3-Way Handshake",
	      "createdAt": "2026-01-21T09:12:34Z"
	    },
	    {
	      "solvedQuizId": 5,
	      "category": "운영체제",
	      "mainQuizId": 7,
	      "mainQuizTitle": "프로세스와 스레드의 차이",
	      "createdAt": "2026-01-20T15:41:10Z"
	    }
	  ],
	  "normal": [
	    {
	      "solvedQuizId": 8,
	      "category": "데이터베이스",
	      "mainQuizId": 12,
	      "mainQuizTitle": "인덱스의 동작 원리",
	      "createdAt": "2026-01-18T11:05:22Z"
	    },
	    {
	      "solvedQuizId": 10,
	      "category": "Java",
	      "mainQuizId": 14,
	      "mainQuizTitle": "JVM 메모리 구조",
	      "createdAt": "2026-01-17T20:30:55Z"
	    }
	  ],
	  "low": [
	    {
	      "solvedQuizId": 13,
	      "category": "HTTP",
	      "mainQuizId": 20,
	      "mainQuizTitle": "HTTP 상태 코드",
	      "createdAt": "2026-01-10T08:12:03Z"
	    },
	    {
	      "solvedQuizId": 15,
	      "category": "기초",
	      "mainQuizId": 25,
	      "mainQuizTitle": "변수와 타입",
	      "createdAt": "2026-01-05T14:44:01Z"
	    }
	  ]
	}
}
```

---

## 에러 케이스
</details>

## `GET /users/solved-quizzes/category-comprehension`
- 개요: 현재 사용자가 푼 문제 중, 카테고리별 이해도를 조회한다.

<details><summary>상세 내용</summary>

# 설명

- 현재 사용자가 푼 문제 중, 카테고리별 이해도를 조회한다.

# 1. Request

### 요청 URL

- `POST` : `/path`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type |  |
| temp | … |

---

## Request Body (필요 시)

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
|  |  |  |  |

### 요청 예시

```bash

```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
|  |  |  |

---

## 정상 응답 (200)

```json
{
  "success": true,         // true: 성공, false: 실패
  "message": "성공했습니다",          // 사용자/개발자용 메시지
  "errorCode": null,   // 실패시 에러 코드 문자열(비지니스 오류 식별용), 성공이면 null
	  "data": {
		  "comprehensionData": [
		    {
		      "category": "네트워크",
		      totalSolved: 12,
		      high: 10,
		      medium: 2,
		      low: 0,
		      comprehensionScore: 4.83, // 매우 우수
		    },
		    {
		      "category": '자료구조',
		      totalSolved: 20,
		      high: 12,
		      medium: 6,
		      low: 2,
		      comprehensionScore: 4.2, // 우수
		    },
		    {
		      "category": '알고리즘',
		      totalSolved: 15,
		      high: 8,
		      medium: 5,
		      low: 2,
		      comprehensionScore: 3.73, // 우수
		    },
		    {
		      "category": '데이터베이스',
		      totalSolved: 18,
		      high: 5,
		      medium: 9,
		      low: 4,
		      comprehensionScore: 3.22, // 보통
		    },
		    {
		      "category": '운영체제',
		      totalSolved: 8,
		      high: 2,
		      medium: 4,
		      low: 2,
		      comprehensionScore: 3.0, // 보통
		    },
		    {
		      "category": '소프트웨어공학',
		      totalSolved: 10,
		      high: 3,
		      medium: 3,
		      low: 4,
		      comprehensionScore: 2.6, // 보통 (하한선)
		    },
		    {
		      "category": '컴퓨터구조',
		      totalSolved: 6,
		      high: 1,
		      medium: 2,
		      low: 3,
		      comprehensionScore: 2.0, // 미흡
		    },
		    {
		      "category": '프로그래밍 언어',
		      totalSolved: 14,
		      high: 2,
		      medium: 5,
		      low: 7,
		      comprehensionScore: 2.14, // 미흡
		    },
		  ]
		}
}
```

---

## 에러 케이스
</details>

## `GET users/solved-quizzes/statistics`  
- 개요: 지금까지 푼 퀴즈에 대한 통계

<details><summary>상세 내용</summary>

# 설명

- 현재 사용자가 푼 퀴즈의 갯수 및 진행률을 조회한다.

# 1. Request

### 요청 URL

- `GET` : `/users/solved-quizzes/statistics`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type |  |
| temp | … |

---

## Request Body (필요 시)

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
|  |  |  |  |

### 요청 예시

```bash

```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
|  |  |  |

---

## 정상 응답 (200)

```json
{
    "success": true,
    "message": "성공적으로 처리되었습니다.",
    "errorCode": null,
    "data": {
        "solvedData": [
			    {
			      category: '자료구조',
			      solvedQuizAmount: 42,
			      totalQuizAmount: 50,
			      percentage: 84,
			    },
			    {
			      category: '알고리즘',
			      solvedQuizAmount: 35,
			      totalQuizAmount: 78,
			      percentage: 45,
			    },
			    {
			      category: '운영체제',
			      solvedQuizAmount: 38,
			      totalQuizAmount: 50,
			      percentage: 76,
			    },
			    {
			      category: '네트워크',
			      solvedQuizAmount: 45,
			      totalQuizAmount: 50,
			      percentage: 90,
			    },
			    {
			      category: '데이터베이스',
			      solvedQuizAmount: 38,
			      totalQuizAmount: 50,
			      percentage: 76,
			    },
			    {
			      category: '소프트웨어공학',
			      solvedQuizAmount: 32,
			      totalQuizAmount: 50,
			      percentage: 64,
			    },
			    {
			      category: '컴퓨터구조',
			      solvedQuizAmount: 50,
			      totalQuizAmount: 50,
			      percentage: 100,
			    },
			 ]
    }
}
```

---

## 에러 케이스
</details>  

---

# 📢 feedback

## `POST /feedback` 

- 개요: AI 피드백을 생성한다.

<details><summary>상세 내용</summary>

# 설명

- 퀴즈정보, 나의 답변 및 체크리스트 결과를 기반으로 AI 피드백을 생성한다.

# 1. Request

### 요청 URL

- `POST` : `/path`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type |  |

---

## Request Body (필요 시)

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| mainQuizId | number | Y | 말하기 퀴즈 아이디 |
| solvedQuizId | number | Y | 푼 퀴즈 아이디 |

### 요청 예시

```bash
{
		"mainQuizId" : 1,
		"solvedQuizId" : 1
}
```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
|  |  |  |

---

## 정상 응답 (200)

```json
{
  "success": true,
  "message": "성공했습니다.",
  "errorCode": null,
  "data": {AI 피드백 내용}
}
```

### AI 피드백 내용

```tsx
{
  "success": true,
  "message": "성공적으로 처리되었습니다.",
  "errorCode": null,
  "data": {
    "solvedQuizDetail": {
        "mainQuizId": "1",
        "quizCategory": {
		          "quizCategoryId": "1",
		          "name": "네트워크"
        },
        "title": "TCP vs UDP 프로토콜 비교",
        "content": "TCP와 UDP의 차이점을 설명하고, 각각 어떤 상황에서 사용되는지 실제 예시와 함께 서술하세요.",
        "keywords": [
		          {
		            "quizKeywordId": "2",
		            "keyword": "TCP 3-way handshake",
		            "description": "서버와의 신뢰성 있는 연결을 수립하는 과정"
		          },
		          {
		            "quizKeywordId": "3",
		            "keyword": "TLS (HTTPS)",
		            "description": "암호화된 통신을 위한 보안 연결 과정"
		          },
		          {
		            "quizKeywordId": "4",
		            "keyword": "HTTP 요청/응답",
		            "description": "클라이언트와 서버 간의 실제 데이터 교환"
		          },
		          {
		            "quizKeywordId": "5",
		            "keyword": "렌더링",
		            "description": "받은 HTML/CSS/JS를 화면에 그리는 과정"
		          },
		          {
		            "quizKeywordId": "1",
		            "keyword": "DNS",
		            "description": "도메인 이름을 IP 주소로 변환하는 과정"
		          }
		        ],
        "userChecklistProgress" : {
			        "checklistCount" : 5, // 전체 체크리스트
			        "checkedCount" : 3    // 체크된 체크리스트 수
        }
    },
    "aiFeedbackResult": {
      "includedKeywords": [
	        {
	          "keyword": "TCP 3-way handshake",
	          "isIncluded": false
	        },
	        {
	          "keyword": "TLS (HTTPS)",
	          "isIncluded": false
	        },
	        {
	          "keyword": "HTTP 요청/응답",
	          "isIncluded": false
	        },
	        {
	          "keyword": "렌더링",
	          "isIncluded": false
	        },
	        {
	          "keyword": "DNS",
	          "isIncluded": false
	        }
      ],
      "keywordsFeedback": "사용자가 답변한 키워드에 대한 피드백 - 키워드 X, X 에 대한 답변이 누락 ~~~ ",
      "complementsFeedback": "보완해볼 포인트",
      "followUpQuestions": [
	        "TCP와 UDP의 가장 큰 차이점은 무엇인가요?",
	        "각 프로토콜이 신뢰성 측면에서 어떤 특징을 가지는지 설명해주세요.",
	        "웹 브라우징 시 주로 사용되는 프로토콜은 무엇이며 그 이유는 무엇인가요?"
      ]
	  }
}
```

---

## 에러 케이스

</details>


## `GET feedback/:solvedQuizId`  

- 개요: 피드백 결과를 조회한다.

<details><summary>상세 내용</summary>

# 설명

- AI가 생성한 말하기 연습 피드백 결과를 조회하는 API입니다.
- 로그인 사용자 또는 게스트 사용자 모두 사용할 수 있으며, 본인이 풀이한 퀴즈의 피드백만 조회할 수 있습니다.
- 게스트 사용자의 경우 쿠키 기반으로 사용자를 식별합니다 (24시간 유효)

# 1. Request

### 요청 URL

- `GET` : `/feedback/:solvedQuizId`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Authorization | `Bearer {accessToken}` (선택, 로그인 사용자) |
| Cookie | `guest_user_id={uuid}` (게스트 사용자 자동 설정) |

### **Path Parameters**

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| solvedQuizId | number | O | 조회할 피드백 결과 ID |

---

## Request Body (필요 시)

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
|  |  |  |  |

### 요청 예시

```bash
# 로그인 사용자
curl -X GET "https://api.example.com/feedback/1" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."

# 게스트 사용자
curl -X GET "https://api.example.com/feedback/1" \
  -b "guest_user_id=550e8400-e29b-41d4-a716-446655440000"
```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| solvedQuizDetail | object | 퀴즈 상세 정보 |
| solvedQuizDetail.mainQuizId | number | 메인 퀴즈 ID |
| solvedQuizDetail.quizCategory | string | 퀴즈 카테고리 |
| solvedQuizDetail.title | string | 퀴즈 제목 |
| solvedQuizDetail.content | string | 퀴즈 내용 |
| solvedQuizDetail.keywords | QuizKeyword[] | 퀴즈 키워드 목록 |
| solvedQuizDetail.difficultyLevel | string | 난이도 (`상` / `중` / `하`) |
| solvedQuizDetail.userChecklistProgress | object | 체크리스트 진행 상황 |
| solvedQuizDetail.userChecklistProgress.checklistCount | number | 전체 체크리스트 항목 수 |
| solvedQuizDetail.userChecklistProgress.checkedCount | number | 체크한 항목 수 |
| solvedQuizDetail.importance | string | 중요도 (`HIGH` / `NORMAL` / `LOW`) |
| aiFeedbackResult | object | AI 피드백 결과 (JSON) |

---

## 정상 응답 (200)

```json
{
  "solvedQuizDetail": {
    "mainQuizId": 1,
    "quizCategory": "NETWORK",
    "title": "TCP 3-way handshake에 대해 설명하세요",
    "content": "TCP 연결 수립 과정인 3-way handshake의 각 단계를 설명하세요.",
    "keywords": [
      { "keyword": "SYN" },
      { "keyword": "ACK" },
      { "keyword": "3-way handshake" }
    ],
    "difficultyLevel": "중",
    "userChecklistProgress": {
      "checklistCount": 3,
      "checkedCount": 2
    },
    "importance": "HIGH"
  },
  "aiFeedbackResult": {
    "score": 85,
    "summary": "TCP 3-way handshake의 핵심 개념을 잘 설명하였습니다.",
    "strengths": ["SYN, ACK 플래그의 역할을 정확히 설명"],
    "improvements": ["TIME_WAIT 상태에 대한 추가 설명 필요"]
  }
}

```

---

## 에러 케이스

| HTTP 상태 코드 | 에러 메시지 | 설명 |
| --- | --- | --- |
| 400 | 요청 데이터 형식이 올바르지 않습니다. | `solvedQuizId`가 숫자가 아닌 경우 |
| 404 | 해당 말하기 연습 결과 기록을 찾을 수 없습니다. | 해당 ID의 풀이 기록이 없거나, 본인의 기록이 아니거나, AI 피드백이 아직 생성되지 않은 경우 |
| 404 | 해당 말하기 연습을 찾을 수 없습니다. | 연관된 메인 퀴즈를 찾을 수 없는 경우 |
| 404 | 해당 유저를 찾을 수 없습니다. | 사용자 정보를 찾을 수 없는 경우 |
| 500 | 서버 내부 처리 중 예상치 못한 오류가 발생했습니다. | 서버 내부 오류 |


</details>

## `/feedback/[solvedQuizId]/speech-text`
- 개요: 메인 퀴즈에서 답변 텍스트를 조회합니다. 


<details><summary>상세 내용</summary>

# 설명

- 사용자가 말하기 연습에서 답변한 텍스트를 조회하는 API입니다.
- 로그인 사용자 또는 게스트 사용자 모두 사용할 수 있으며, 본인의 풀이 기록만 조회할 수 있습니다.
- 게스트 사용자의 경우 쿠키 기반으로 사용자를 식별합니다 .

# 1. Request

### 요청 URL

- `GET` : `/feedback/:solvedQuizId/speech-text`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Authorization | `Bearer {accessToken}` (선택, 로그인 사용자) |
| Cookie | `guest_user_id={uuid}` (게스트 사용자 자동 설정) |

### Path Parameters

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| solvedQuizId | number | O | 조회할 말하기 연습 결과 ID |

---

## Request Body (필요 시)

- 없음

### 요청 예시

```bash
# 로그인 사용자
curl -X GET "https://api.example.com/feedback/1/speech-text" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..."

# 게스트 사용자
curl -X GET "https://api.example.com/feedback/1/speech-text" \
  -b "guest_user_id=550e8400-e29b-41d4-a716-446655440000"
```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| speechText | string | 사용자가 답변한  텍스트  |

---

## 정상 응답 (200)

```json
{
  "speechText": "TCP 3-way handshake는 클라이언트와 서버 간 연결을 수립하는 과정입니다. 
   먼저 클라이언트가 SYN 패킷을 보내고, 서버가 SYN-ACK로 응답한 뒤, 클라이언트가 ACK를 보내면 연결이 수립됩니다."
}
```  

---

## 에러 케이스

| HTTP 상태 코드 | 에러 메시지 | 설명 |
| --- | --- | --- |
| 400 | 요청 데이터 형식이 올바르지 않습니다. | `solvedQuizId`가 숫자가 아닌 경우 |
| 404 | 해당 말하기 연습 결과 기록을 찾을 수 없습니다. | 해당 ID의 풀이 기록이 없거나, 본인의 기록이 아닌 경우 |
| 500 | 서버 내부 처리 중 예상치 못한 오류가 발생했습니다. | 서버 내부 오류 |

</details>

---

# 👥 auth

## `POST /auth/login/naver`
- 개요: 네이버 로그인 후 서비스 전용 Access Token과 Refresh Token을 발급

<details><summary>상세 내용</summary>

# 설명

- 프론트엔드에서 네이버 로그인 후 받은 `Authorization Code`를 서버로 전달하여, 서비스 전용 Access Token과 Refresh Token을 발급받습니다. (회원가입이 안 된 경우 자동 회원가입 처리)

# 1. Request

### 요청 URL

- `POST` : `/api/auth/login/naver`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | application/json |
| temp | … |

---

## Request Body (필요 시)

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| code | string | y | 네이버 인증 후 발급 받은 인증 코드(Authorization Code) |
| state | string | y | CSRF 방지를 위해 네이버 요청 시 보냈던 상태 값 |

### 요청 예시

```bash
{
  "code": "A7s8F9d0...",
  "state": "random_state_string"
}
```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| success | boolean | 성공 여부 |
| message | string | 응답 메시지 |
| data.accessToken | string | 서비스 API 접근용 JWT |
| data.refreshToken | string | 토큰 갱신용 JWT |
| data.user.uuid | string | 사용자 고유 식별 |
| data.user.username | string | 사용자 이름 (네이버 이름) |

---

## 정상 응답 (200)

```json
{
  "success": true,
  "message": "성공적으로 처리되었습니다.",
  "errorCode": null,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1...",
    "refreshToken": "eyJhbGciOiJIUzI1...",
    "user": {
      "uuid": "550e8400-e29b-41d4-a716-446655440000",
      "username": "홍길동"
    }
  }
}
```

---

## 에러 케이스

**NAVER_TOKEN_FAILED 네이버 인증 토큰 발급에 실패했습니다.**

전달된 code가 유효하지 않거나 만료됨

**NAVER_PROFILE_FAILED 네이버 프로필 조회에 실패했습니다.** 

네이버 측 서버 오류 또는 접근 권한 없음
</details>

## `POST /auth/login/test`  
- 개요: 개발 서버 전용, 테스터로 로그인 및 Access Token/ Refresh Token 발급  

<details><summary>상세 내용</summary>

# 설명

- 개발 서버 전용 로그인 기능입니다.  
- jwt 인증 용도의 쿠키를 발급받아서, 서버 인증을 할 수 있도록 만들었습니다.  

# 1. Request

### 요청 URL

- `POST` : `/auth/login/test`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| credentials | include |

---

## Request Body (필요 시)

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| username | string | X | 저장할 username |

### 요청 예시

```bash
{
  "username": "테스터"
}
```

---

# 2. Response

## Response Body

기본 반환값입니다.  

---

## 정상 응답 (200)

```json
{
  "success": true,
  "message": "성공적으로 처리되었습니다.",
  "errorCode": null,
  "data": {}
}
```  

---

## 에러 케이스

`403 FORBIDDEN_ON_PRODUCTION` 

배포 서버에서 사용할 경우 발생하는 오류입니다.
</details>

## `POST /auth/refresh`
- 개요: Access Token가 만료되어 새로운 Access Token과 Refresh Token을 발급

<details><summary>상세 내용</summary>

# 설명

- 만료된 Access Token을 대신하여, 가지고 있는 **Refresh Token**으로 새로운 Access Token과 Refresh Token을 발급받습니다

# 1. Request

### 요청 URL

- `POST` : `/auth/refresh`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | application/json |
| temp | … |

---

## Request Body (필요 시)

| 필드명 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| refreshToken | string | y | 이전에 발급받은 Refresh Token |

### 요청 예시

```bash
{
  "refreshToken": "eyJhbGciOiJIUzI1..."
}
```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| success | boolean | 성공 여부 |
| message | string | 응답 메시지 |
| data.accessToken | string | **새로 발급된** Access Token |
| data.refreshToken | string | **새로 발급된** Refresh Token (기존 토큰 폐기됨) |

---

## 정상 응답 (200)

```json
{
  "success": true,
  "message": "성공적으로 처리되었습니다.",
  "errorCode": null,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1...",
    "refreshToken": "eyJhbGciOiJIUzI1..."
  }
}
```

---

## 에러 케이스

**REFRESH_TOKEN_INVALID 유효하지 않은 리프레시 토큰입니다.**

DB(Redis)에 저장된 토큰과 다르거나 없음 

**REFRESH_TOKEN_EXPIRED  리프레시 토큰이 만료되었습니다.** 

토큰의 유효기간(7일)이 지남, 재로그인 필요
</details>

## `POST /auth/logout` 
- 개요: 로그인 시 발급된 Access Token / Refresh Token 기반 인증 정보를 무효화   

<details><summary>상세 내용</summary>

# 설명

- - 로그인 시 발급된 Access Token / Refresh Token 기반 인증 정보를 무효화하는 로그아웃 API입니다.  
- 브라우저에 저장된 모든 인증 관련 쿠키를 삭제하고 Redis에 저장된 RT로 제거하여 재발급을 차단합니다.    

# 1. Request

### 요청 URL

- `POST` : `/api/auth/logout`

### 요청 헤더

| 항목 | 값 |
| --- | --- |
| Content-Type | application/json |
| Cookie | accessToken, refreshToken, username |

---

## Request Body (필요 시)
로그아웃 API는 Request Body를 사용하지 않으며, 브라우저에 저장된 인증 관련 쿠키를 기반으로 동작합니다.  

### 요청 예시

```bash
POST /api/auth/logout HTTP/1.1
Host: api.example.com
Content-Type: application/json
Cookie: refreshToken=eyJ...

POST /api/auth/logout HTTP/1.1
Host: csbbokbbok.duckdns.org
Content-Type: application/json
Cookie: username=%EB%B0%95%ED%98%9C%EB%A...; 
				refreshToken=eyJhbGciOiJIUzI1NiIsIn...;
				accessToken=eyJhbGciOiJIUzI1NiIsIn...;
```

---

# 2. Response

## Response Body

| 필드명 | 타입 | 설명 |
| --- | --- | --- |
| success | boolean | 성공 여부 |

---

## 정상 응답 (200)

```json
{
  "success": true
}
```

---

## 에러 케이스
Refresh Token이 없거나 만료된 경우에도 로그아웃은 항상 성공하도록 설계했습니다.    
</details> 

























































































