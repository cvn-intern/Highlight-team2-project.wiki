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
|number_of_round|integer| true | the number of round which players will play |
|time_per_round|integer|true|the time from start to end every round|
| theme | string | true | id of theme that created or available |
| thumbnail | string | true | the photo of the theme |
| is_public| boolean | true | public or private to anyone |
|language|string|true|the main language in room|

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
    "host": number,
    "theme": number,
    "language": string,
    "created_at": Date,
    "updated_at": Date
}
```

** Example
```json
{
    "id": 5,
    "code_room": "HWVJY51G_5",
    "max_player": 8,
    "time_per_round": 60,
    "number_of_round": 3,
    "thumbnail": "https://cdn-icons-png.flaticon.com/512/5205/5205074.png",
    "is_public": true,
    "host": 70,
    "theme": 1,
    "language": "en",
    "created_at": "2023-07-18T09:49:32.064Z",
    "updated_at": "2023-07-18T09:49:32.064Z"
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