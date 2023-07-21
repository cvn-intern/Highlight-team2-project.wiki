# Login with Google API

## Summary:
This API is used to login with Google

### **Header :**
- headers:
```json
    {

        "Authorization": "Bearer token"

    }
```

## Endpoint:
`POST: /api/v1/auth/google/login`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| token | string| true  | google's token for getting account information  |


### Response:
* Success
```json
{
    "user": {
        "nickname": string,
        "avatar": string,
        "language": "en",
        "provider": string,
        "id_provider": string,
        "id": number,
        "is_guest": boolean,
        "created_at": Date,
        "updated_at": Date
    },
    "accessToken": string
}
```

** Example
```json
{
    "user": {
        "nickname": "userwce1j7",
        "avatar": "https://yt3.googleusercontent.com/-CFTJHU7fEWb7BYEb6Jh9gm1EpetvVGQqtof0Rbh-VQRIznYYKJxCaqv_9HeBcmJmIsp2vOO9JU=s900-c-k-c0x00ffffff-no-rj",
        "language": "en",
        "provider": "google",
        "id_provider": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9",
        "id": 285,
        "is_guest": false,
        "created_at": "2023-07-20T04:03:58.914Z",
        "updated_at": "2023-07-20T04:03:58.914Z"
    },
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Mjg1LCJpYXQiOjE2ODk4MjcxOTYsImV4cCI6MTY4OTkxMzU5Nn0.ZaJcEUcAAOq0FrD0F_3Ic3SFj3s8nNTbjPCoTTrsBhY"
}
```
* Failed
```json
{
    "message": string,
    "error": string,
    "statusCode": number
}
```

** Example
```json

```
Response codes:
- 200: OK
- 400: Bad Request
- 500: Internal server error