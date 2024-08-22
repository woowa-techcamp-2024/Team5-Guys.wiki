# REST API 문서

## 공통 응답 구조

```json
{
  "statusCode": int,
  "message": string,
  "data": T
}
```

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