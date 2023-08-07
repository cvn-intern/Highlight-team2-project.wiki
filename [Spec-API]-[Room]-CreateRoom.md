# Create room page API

## Summary:
This API is used to create a new room

### **Header :**
- headers:
```json
    {

        "Authorization": "Bearer token"

    }
```

## Endpoint:
`POST: /api/v1/rooms`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| max_player | integer | true | maximum player that the room can accommodate |
| words_collection_id | integer | true | the id of words collection this room use
| number_of_round | integer | true | the number of round which players will play |
| time_per_round | integer | true | the time from start to end every round|
| is_public | boolean | true | public or private to anyone |

### Response:
* Success
```json
{
    "id": number,
    "code_room": string,
    "host_id": number,
    "words_collection_id": number,
    "is_created_by_system": false,
    "max_player": number,
    "time_per_round": number,
    "number_of_round": number,
    "thumbnail": string,
    "is_public": boolean,
    "theme": number,
    "language_code": string,
    "satus": string,
    "created_at": Date,
    "updated_at": Date
}
```

** Example
```json
{
    "id": 2,
    "code_room": "5C3N2Y6_2",
    "host_id": 5,
    "words_collection_id": 1,
    "is_created_by_system": false,
    "max_player": 8,
    "time_per_round": 60,
    "number_of_round": 3,
    "thumbnail": "https://media.istockphoto.com/vectors/animal-circle-pattern-vector-id175606088?k=6&m=175606088&s=170667a&w=0&h=h8NFINyj_616W34sy_2bSq7s_NfVQhOzJHiU6p1NkGc=",
    "is_public": true,
    "language_code": "en",
    "status": "wait-for-players",
    "created_at": "2023-08-07T09:33:08.587Z",
    "updated_at": "2023-08-07T09:33:08.587Z"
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
- 403: Forbidden
- 400: Bad Request
- 500: Internal server error