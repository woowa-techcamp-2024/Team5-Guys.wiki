# REST API 문서
## Project API

### 프로젝트 정보 조회

#### HTTP Request

```http
GET /v1/projects/100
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
    "id": 100,
    "name": "My First Project",
    "createdAt": "2023-08-10T08:00:00Z",
    "updatedAt": "2023-08-22T11:30:00Z"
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
  "name": "New Project"
}
```

#### Response

```json
{
  "statusCode": 201,
  "message": "Success",
  "data": {
    "id": 101,
    "name": "New Project",
    "createdAt": "2023-08-22T15:00:00Z",
    "updatedAt": "2023-08-22T15:00:00Z"
  }
}
```

### 프로젝트 정보 수정

#### HTTP Request

```http
PUT /v1/projects/100
```

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| projectId | Long | 프로젝트 ID |

#### Request Body

```json
{
  "name": "Updated Project Name"
}
```

#### Response

```json
{
  "statusCode": 200,
  "message": "Success",
  "data": {
    "id": 100,
    "name": "Updated Project Name",
    "createdAt": "2023-08-10T08:00:00Z",
    "updatedAt": "2023-08-22T16:30:00Z"
  }
}
```

### 프로젝트 삭제

#### HTTP Request

```http
DELETE /v1/projects/101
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
  "data": 101
}
```

## App API

### 프로젝트의 앱 목록 조회

#### HTTP Request

```http
GET /v1/projects/100/apps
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
      "id": 1,
      "projectId": 100,
      "name": "My Web App",
      "appType": "WEB",
      "token": "abc123def456",
      "createdAt": "2023-08-15T10:30:00Z"
    },
    {
      "id": 2,
      "projectId": 100,
      "name": "My Mobile App",
      "appType": "MOBILE",
      "token": "ghi789jkl012",
      "createdAt": "2023-08-16T14:45:00Z"
    }
  ]
}
```

### 특정 앱 정보 조회

#### HTTP Request

```http
GET /v1/projects/100/apps/1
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
    "id": 1,
    "projectId": 100,
    "name": "My Web App",
    "appType": "WEB",
    "token": "abc123def456",
    "createdAt": "2023-08-15T10:30:00Z"
  }
}
```

### 새 앱 생성

#### HTTP Request

```http
POST /v1/projects/100/apps
```

#### Path Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| projectId | Long | 프로젝트 ID |

#### Request Body

```json
{
  "name": "New Test App",
  "appType": "SERVER"
}
```

#### Response

```json
{
  "statusCode": 200,
  "message": "Success",
  "data": {
    "id": 3,
    "projectId": 100,
    "name": "New Test App",
    "appType": "SERVER",
    "token": "mno345pqr678",
    "createdAt": "2023-08-22T09:00:00Z"
  }
}
```

### 앱 삭제

#### HTTP Request

```http
DELETE /v1/projects/100/apps/3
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
  "data": 3
}
```



## 로그 API

### 로그 생성

#### HTTP Request

```http
POST /logs
```

#### Headers

```
Content-Type: application/json
app-key: abc123def456
```

#### Request Body

```json
{
  "logLevel": "INFO",
  "logData": "User logged in",
  "timestamp": "2023-06-13T14:30:00Z"
}
```

#### Response

##### Success

Status: 201 Created
Body: None

##### Error Responses

400 Bad Request
- 애플리케이션 키가 누락되었거나 유효하지 않은 경우
- 요청 본문의 필드가 유효하지 않은 경우 (예: 필수 필드 누락, 형식 불일치 등)

#### Notes

- app-key는 유효한 애플리케이션 키여야 합니다.
- logLevel과 logData는 비어있지 않아야 합니다.
- timestamp는 반드시 유효한 날짜/시간 형식이어야 합니다.