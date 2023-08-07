# Create theme page API

## Summary:
This API is used to create a new theme 

## Endpoint:
`POST: /api/v1/themes`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| name | string | true | name of theme|
| thumbnail | string | true | image to describe theme|

### Response:
* Success
```json
{
    "name": string,
    "thumbnail": string,
    "id": number
}
```

** Example
```json
{
    "name": "animal",
    "thumbnail": "https://cdn-icons-png.flaticon.com/512/5205/5205074.png",
    "id": 2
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
    "message": [
        "thumbnail should not be empty"
    ],
    "error": "Bad Request",
    "statusCode": 400
}
```

### Status code:
* 200: OK
* 400: Bad request
* 403: Forbidden
* 500: Internal server error