# Create room page API

## Summary:
This API is used to create a new room

## Endpoint:
`POST: /api/v1/room/creator`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| total_player | number | true | maximum player that the room can accommodate |
| max_point | number | true | the first player touch max_point will be the winner |
| isPublic | boolean | true | public or private to anyone |
| theme_id | string | true | id of theme that created or available |

### Response:
* Success
```
   {

        "statusCode ": 200,

        "success": true,

        "message": "You have created a new room successfully"

    }
```
* Failed
```
   {

        "statusCode ": 40*,

        "success": false,

        "error": "..."

    }
```

### Status code:
* 200: The request is successfully
* 400: Bad request
* 500: Internal server error