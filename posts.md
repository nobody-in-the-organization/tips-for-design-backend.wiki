
## Index

### Path

`GET /api/v1/posts`

### Request Header

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| access-token | string | JNjaNwEufakBF6SW7cuIRg |
| client | string | 82mo94iMUuAWSViEN5eSfA |
| uid | string | u1@gmail.com |

### Response Header

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| access-token | string | asSQE3WlKJbBAXJAk_hzw |
| token-type | string | Bearer |
| expiry | integer | 1523470384 |
| etag | string | W/"c47a3e6b9db6af3d6a05517c8d6d731c" |
| uid | string | u1@gmail.com |
| client | string | 82mo94iMUuAWSViEN5eSfA |

### Response Body

```json
[
    {
        "id": 1,
        "uid": "0d1B5csOQ6s",
        "title": "first post",
        "content": "Hello World",
        "created_at": "2018-03-28T18:49:25.630Z",
        "updated_at": "2018-03-28T18:49:25.630Z",
        "user_id": 1
    }
]
```

### Show


### Path

`GET /api/v1/posts/:id`

### Params

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| id | integer | 1 |

### Request Header

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| access-token | string | JNjaNwEufakBF6SW7cuIRg |
| client | string | 82mo94iMUuAWSViEN5eSfA |
| uid | string | u1@gmail.com |

### Response Header

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| access-token | string | I0FvQE3WlKJbBAXJAk_hzw |
| token-type | string | Bearer |
| expiry | integer | 1523470384 |
| etag | string | W/"c47a3e6b9db6af3d6a05517c8d6d731c" |
| uid | string | u1@gmail.com |
| client | string | 82mo94iMUuAWSViEN5eSfA |

### Response Body

```json
{
    "id": 1,
    "uid": "0d1B5csOQ6s",
    "title": "first post",
    "content": "Hello World",
    "created_at": "2018-03-28T18:49:25.630Z",
    "updated_at": "2018-03-28T18:49:25.630Z",
    "user_id": 1
}
```


### Create


### Path

`POST /api/v1/posts`

### Request Header

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| access-token | string | JNjaNwEufakBF6SW7cuIRg |
| client | string | 82mo94iMUuAWSViEN5eSfA |
| uid | string | u1@gmail.com |

### Request Body

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| post[title] | string | your title |
| post[content] | string | your content |

### Response Header

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| access-token | string | DymrkxaKQwWxjPQji1NxQQ |
| token-type | string | Bearer |
| expiry | integer | 1523470384 |
| etag | string | W/"c47a3e6b9db6af3d6a05517c8d6d731c" |
| uid | string | u1@gmail.com |
| client | string | 82mo94iMUuAWSViEN5eSfA |

### Response Body

```json
{
    "id": 4,
    "uid": "fXP4Rj2X18E",
    "title": "your title",
    "content": "your content",
    "created_at": "2018-03-28T19:01:31.938Z",
    "updated_at": "2018-03-28T19:01:31.938Z",
    "user_id": 1
}
```



### Update


### Path

`PATCH/PUT /api/v1/posts/:id`

### Params

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| id | integer | 1 |

### Request Header

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| access-token | string | JNjaNwEufakBF6SW7cuIRg |
| client | string | 82mo94iMUuAWSViEN5eSfA |
| uid | string | u1@gmail.com |

### Request Body

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| post[title] | string | your update title |
| post[content] | string | your update content |

### Response Header

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| access-token | string | DymrkxaKQwWxjPQji1NxQQ |
| token-type | string | Bearer |
| expiry | integer | 1523470384 |
| etag | string | W/"c47a3e6b9db6af3d6a05517c8d6d731c" |
| uid | string | u1@gmail.com |
| client | string | 82mo94iMUuAWSViEN5eSfA |

### Response Body

```json
{
    "id": 4,
    "title": "your update title",
    "content": "your update content",
    "uid": "fXP4Rj2X18E",
    "created_at": "2018-03-28T19:01:31.938Z",
    "updated_at": "2018-03-28T19:04:19.013Z",
    "user_id": 1
}
```




### Destroy


### Path

`DELETE /api/v1/posts/:id`

### Params

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| id | integer | 1 |

### Request Header

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| access-token | string | JNjaNwEufakBF6SW7cuIRg |
| client | string | 82mo94iMUuAWSViEN5eSfA |
| uid | string | u1@gmail.com |

### Response Header

| 欄位 | 值 | 範例 |
| --- | -- | --- |
| access-token | string | DymrkxaKQwWxjPQji1NxQQ |
| token-type | string | Bearer |
| expiry | integer | 1523470384 |
| etag | string | W/"c47a3e6b9db6af3d6a05517c8d6d731c" |
| uid | string | u1@gmail.com |
| client | string | 82mo94iMUuAWSViEN5eSfA |

### Response Body

empty