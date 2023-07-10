# Create theme page API

## Summary:
This API is used to create a new theme 

## Endpoint:
`POST: /api/v1/room/creator/theme`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| user_id | string | true | id of user |
| theme_name | number | true | name of the theme that is created by the official |
| words | array[string] | true | list of guess words |

### Response:
* Success
```
   {

        "statusCode ": 200,

        "success": true,

        "message": "You have created a new theme successfully"
        "data": {
                  "theme_id": string
                }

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