# Update profile user API

## Summary:
This API is used to update profile user
It apply for both guest and logined user

### **Header :**
- headers:
```json
    {

        "Authorization": "Bearer token"

    }
```

## Endpoint:
`POST: /api/v1/users/update-profile`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| nickname| string| true  | nick of user |
| avatar| string| true  | avatar of user |
| language| string| true  | the main language of user |

### Response:
* Success
```json
{
        "nickname": string,
        "avatar": string,
        "language": string,
        "provider": string | null,
        "id_provider": string | null,
        "id": number,
        "is_guest": boolean,
        "created_at": Date,
        "updated_at": Date
}
```

** Example
```json
{
        "nickname": "user63v9zy",
        "avatar": "https://yt3.googleusercontent.com/-CFTJHU7fEWb7BYEb6Jh9gm1EpetvVGQqtof0Rbh-VQRIznYYKJxCaqv_9HeBcmJmIsp2vOO9JU=s900-c-k-c0x00ffffff-no-rj",
        "language": "en",
        "provider": null,
        "id_provider": null,
        "id": 286,
        "is_guest": true,
        "created_at": "2023-07-20T04:03:58.914Z",
        "updated_at": "2023-07-20T04:03:58.914Z"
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
{
    "message": "Forbidden resource",
    "error": "Forbidden",
    "statusCode": 403
}
```
```json
{
    "response": "Avatar is not in default avatars!",
    "status": 400,
    "message": "Avatar is not in default avatars!",
    "name": "HttpException"
}
```

Response codes:
- 200: OK
- 403: Forbidden
- 404: Not found
- 400: Bad Request
- 500: Internal server error