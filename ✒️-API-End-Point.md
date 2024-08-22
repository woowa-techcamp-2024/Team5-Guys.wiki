# REST API 문서

## App API

### 프로젝트의 앱 목록 조회

#### HTTP Request

```http
GET /v1/projects/{projectId}/apps
```

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| projectId | Long | 프로젝트 ID |

#### Response

```json
{
  "statusCode": 200,
  "message": "Success",
  "data": [
    {
      "id": Long,
      "projectId": Long,
      "name": string,
      "appType": string,
      "token": string,
      "createdAt": string
    }
  ]
}
```

### 특정 앱 정보 조회

#### HTTP Request

```http
GET /v1/projects/{projectId}/apps/{appId}
```

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| projectId | Long | 프로젝트 ID |
| appId     | Long | 앱 ID       |

#### Response

```json
{
  "statusCode": 200,
  "message": "Success",
  "data": {
    "id": Long,
    "projectId": Long,
    "name": string,
    "appType": string,
    "token": string,
    "createdAt": string
  }
}
```

### 새 앱 생성

#### HTTP Request

```http
POST /v1/projects/{projectId}/apps
```

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| projectId | Long | 프로젝트 ID |

#### Request Body

```json
{
  "name": string,
  "appType": string
}
```

#### Response

```json
{
  "statusCode": 200,
  "message": "Success",
  "data": {
    "id": Long,
    "projectId": Long,
    "name": string,
    "appType": string,
    "token": string,
    "createdAt": string
  }
}
```

### 앱 삭제

#### HTTP Request

```http
DELETE /v1/projects/{projectId}/apps/{appId}
```

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| projectId | Long | 프로젝트 ID |
| appId     | Long | 앱 ID       |

#### Response

```json
{
  "statusCode": 200,
  "message": "Success",
  "data": Long
}
```

## Project API

### 프로젝트 정보 조회

#### HTTP Request

```http
GET /v1/projects/{projectId}
```

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| projectId | Long | 프로젝트 ID |

#### Response

```json
{
  "statusCode": 200,
  "message": "Success",
  "data": {
    "id": Long,
    "name": string,
    "createdAt": string,
    "updatedAt": string
  }
}
```

### 새 프로젝트 생성

#### HTTP Request

```http
POST /v1/projects
```

#### Request Body

```json
{
  "name": string
}
```

#### Response

```json
{
  "statusCode": 201,
  "message": "Success",
  "data": {
    "id": Long,
    "name": string,
    "createdAt": string,
    "updatedAt": string
  }
}
```

### 프로젝트 정보 수정

#### HTTP Request

```http
PUT /v1/projects/{projectId}
```

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| projectId | Long | 프로젝트 ID |

#### Request Body

```json
{
  "name": string
}
```

#### Response

```json
{
  "statusCode": 200,
  "message": "Success",
  "data": {
    "id": Long,
    "name": string,
    "createdAt": string,
    "updatedAt": string
  }
}
```

### 프로젝트 삭제

#### HTTP Request

```http
DELETE /v1/projects/{projectId}
```

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| projectId | Long | 프로젝트 ID |

#### Response

```json
{
  "statusCode": 200,
  "message": "Success",
  "data": Long
}
```
---

appKey
--


## Response

### Success

- Status: 201 OK
- Body: None

### Error Responses

- 400 Bad Request
    - 애플리케이션 ID가 누락되었거나 양수가 아닌 경우
    - 요청 본문의 필드가 유효하지 않은 경우 (예: 필수 필드 누락, 형식 불일치 등)

### Example

```
http
Copy
POST /logs HTTP/1.1
Content-Type: application/json
app_id: 123

{
  "logLevel": "INFO",
  "logData": "User logged in",
  "timestamp": "2023-06-13T14:30:00Z"
}

```

### Notes

- `app_id`는 반드시 양수여야 합니다.
- `logLevel`과 `logData`는 비어있지 않아야 합니다.
- `timestamp`는 반드시 유효한 날짜/시간 형식이어야 합니다.