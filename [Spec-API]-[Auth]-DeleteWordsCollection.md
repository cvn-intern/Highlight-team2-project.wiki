# Delete Words Collection

## Summary:
This API is used to delete words collection by its id

### **Header :**
- headers:
```json
    {
        "Authorization": "Bearer token"
    }
```

## Endpoint:
`DELETE: /api/v1/words-collection/:id`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| id | number | true  | the words collection id to be deleted |

### Response:
* Success
```json
{
    "statusCode": number,
    "message": string
}
```

** Example
```json
{
    "statusCode": 200,
    "message": "Words collection with id 7 has been deleted successfully"
}
```
* Failed
```json
{
    "statusCode": number,
    "message": string
}
```

** Example
```json
{
    "statusCode": 403,
    "message": "You are not allowed to delete this words collection"
}
```

Response codes:
- 200: OK
- 403: Forbidden
- 404: Not found
- 400: Bad Request
- 500: Internal server error