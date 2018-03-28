
## Sign Up

註冊

### Path

`POST /auth`

### Request Body

| 欄位 | 值 | 必填 | 範例 |
| --- | -- | --- | --- |
| email | string | y | u1@gmail.com |
| password | string | y | 12345678 |
| password_confirmation | string | y | 12345678 |

### Response Body

```json
{
    "status": "success",
    "data": {
        "uid": "u1@gmail.com",
        "id": 1,
        "email": "u1@gmail.com",
        "provider": "email",
        "allow_password_change": false,
        "name": null,
        "nickname": null,
        "image": null,
        "created_at": "2018-03-28T17:53:33.474Z",
        "updated_at": "2018-03-28T17:53:33.618Z"
    }
}
```

## Sign In

登入

### Path

`POST /auth/sign_in`

### Request Body

| 欄位 | 值 | 必填 | 範例 |
| --- | -- | --- | --- |
| email | string | y | u1@gmail.com |
| password | string | y | 12345678 |

### Response Header

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| access-token | string | vJH4a6WGdig55hAwsaCSmw |
| token-type | string | Bearer |
| expiry | integer | 1523469700 |
| etag | string | W/"d6f38629032ef2b3dbf27b0844cddc08" |
| uid | string | u1@gmail.com |
| client | string | 82mo94iMUuAWSViEN5eSfA |

### Response Body

```json
{
    "data": {
        "id": 1,
        "email": "u1@gmail.com",
        "provider": "email",
        "uid": "u1@gmail.com",
        "allow_password_change": false,
        "name": null,
        "nickname": null,
        "image": null
    }
}
```

## Validate Token

驗證 Access Token 是否合法，所有的 access token 只能使用一次，不過感覺沒什麼用

### Path

`GET /auth/validate_token`

### Request Params

| 欄位 | 值 | 必填 | 範例 |
| --- | -- | --- | --- |
| email | string | y | u1@gmail.com |
| password | string | y | 12345678 |

### Response Header

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| access-token | string | JNjaNwEufakBF6SW7cuIRg |
| token-type | string | Bearer |
| expiry | integer | 1523470384 |
| etag | string | W/"c47a3e6b9db6af3d6a05517c8d6d731c" |
| uid | string | u1@gmail.com |
| client | string | 82mo94iMUuAWSViEN5eSfA |

### Request Body

```json
{
    "success": true,
    "data": {
        "id": 1,
        "provider": "email",
        "uid": "u1@gmail.com",
        "allow_password_change": false,
        "name": null,
        "nickname": null,
        "image": null,
        "email": "u1@gmail.com"
    }
}
```