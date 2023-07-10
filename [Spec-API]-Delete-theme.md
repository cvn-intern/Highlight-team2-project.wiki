# Delete theme API

## Summary:
This API is used to delete the theme that the user already created 

## Endpoint:
`DELETE: /api/v1/room/creator/{user_theme_id}`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|


### Response:
* Success
```
   {

        "statusCode ": 200,

        "success": true,

        "message": "You have deleted your theme successfully"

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