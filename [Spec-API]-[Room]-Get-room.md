# Get information of specific room API

## Summary:
This API is used to get information of specific room

### **Header :**
- headers:
```json
    {

        "Authorization": "Bearer token"

    }
```

## Endpoint:
`POST: /api/v1/rooms/:codeRoom`

### Request:

### Response:
* Success
```json
{
    "id": number,
    "code_room": string,
    "max_player": number,
    "time_per_round": number,
    "number_of_round": number,
    "thumbnail": string,
    "is_public": boolean,
    "created_at": Date,
    "updated_at": Date,
    "language": {
        "name": string,
    },
    "words_collection": {
        "id": number,
        "theme": {
            "name": string,
        }
    },
    "participants": number
}
```

** Example
```json
{
    "id": 1,
    "code_room": "ULSKJSH_1",
    "max_player": 8,
    "time_per_round": 60,
    "number_of_round": 3,
    "thumbnail": "https://media.istockphoto.com/vectors/animal-circle-pattern-vector-id175606088?k=6&m=175606088&s=170667a&w=0&h=h8NFINyj_616W34sy_2bSq7s_NfVQhOzJHiU6p1NkGc=",
    "is_public": true,
    "created_at": "2023-07-24T13:42:17.135Z",
    "updated_at": "2023-07-24T13:42:17.135Z",
    "language": {
        "name": "English"
    },
    "words_collection": {
        "id": 1,
        "theme": {
            "name": "animal"
        }
    },
    "participants": 0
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

Response codes:
- 200: OK
- 404: Not found
- 403: Forbidden
- 400: Bad Request
- 500: Internal server error