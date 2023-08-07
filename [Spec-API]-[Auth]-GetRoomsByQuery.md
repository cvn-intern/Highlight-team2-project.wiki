# Get rooms by query

## Summary:
This API is used to get all rooms by language_code, theme_id, search
This API is used to get rooms at rooms page

### **Header :**
- headers:
```json
    {
        "Authorization": "Bearer token"
    }
```

## Endpoint:
`POST: /api/v1/rooms?theme=football club&language_code=en&search=foo`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| theme | string| true  | name of theme |
| language_code | string| true  | language code of theme used for rooms |
| search | string| true  | the string is use to search for theme name, language code or room code |

### Response:
* Success
```json
[
    {
        "id": number,
        "thumbnail": string,
        "theme_name": string,
        "code_room": string,
        "number_of_participants": number,
        "max_player": number,
        "language": string,
        "current_round": number,
        "number_of_round": number,
        "is_public": boolean,
        "created_at": string,
        "updated_at": string
    }
]
```

** Example
```json
[
    {
        "id": 1,
        "thumbnail": "https://media.istockphoto.com/vectors/animal-circle-pattern-vector-id175606088?k=6&m=175606088&s=170667a&w=0&h=h8NFINyj_616W34sy_2bSq7s_NfVQhOzJHiU6p1NkGc=",
        "theme_name": "football club",
        "code_room": "ULSKJSH_1",
        "number_of_participants": 0,
        "max_player": 8,
        "language": "en",
        "current_round": 0,
        "number_of_round": 3,
        "is_public": true,
        "created_at": "2023-08-07T05:51:11.363Z",
        "updated_at": "2023-08-07T09:18:26.932Z"
    }
]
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
- 403: Forbidden
- 404: Not found
- 400: Bad Request
- 500: Internal server error