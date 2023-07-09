# Edit theme page API

## Summary:
This API is used to edit the theme that user already created 

## Endpoint:
`PUT: /api/v1/room/creator/{theme_id}`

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

        "message": "You have updated your theme successfully"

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