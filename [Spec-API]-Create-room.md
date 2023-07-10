# Create room page API

## Summary:
This API is used to create a new room

### **Header :**
- headers:
```json
    {

        "Authorisation": "Bearer token"

    }
```

## Endpoint:
`POST: /api/v1/room/create`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| max_player | integer | true | maximum player that the room can accommodate |
| host | string | true | id of the user that created currently create the room |
| theme | string | true | id of theme that created or available |
| max_point | number | true | the first player touch max_point will be the winner |
| thumbnail | string | true | the photo of the theme |
| number_of_round | integer | true | the number of round in a game play |
| visibility | boolean | true | public or private to anyone |

### Response:
* Success
```
   {

        "statusCode ": 201,

        "success": true,

        "message": "You have created a new room successfully"

    }
```
* Failed
```
    {

        "success": false,

        "message": string,

        "statusCode": number

    }
```

Response codes:
- 201: Created successful
- 400: If the request is failed
- 401: If Unauthorised
- 500: If the server is down