# Create words collection

## Summary:
This API is used to create new words collection 

### **Header :**

## Endpoint:
`POST: /api/v1/words-collection`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| theme_id | number | true  | Theme id of the theme this words collection belongs to |
| language_code | string | true  | Determine the language this words collection use |
| words_list | {word: string, difficulty: string}[] | true  | The words list is gonna be added into words collection |

### Response:
* Success
```json
{
    "theme_id": number,
    "creator_id": number,
    "language_code": string,
    "is_created_by_system": boolean,
    "id": number,
    "created_at": string,
    "updated_at": string
}
```

** Example
```json
{
    "theme_id": 1,
    "creator_id": 4,
    "language_code": "en",
    "is_created_by_system": false,
    "id": 6,
    "created_at": "2023-08-07T12:54:16.423Z",
    "updated_at": "2023-08-07T12:54:16.423Z"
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
- 400: Bad Request
- 500: Internal server error