# Get rooms by query

## Summary:
This API is used to words colleciton
This API update words collection, delete all words belong to it 

### **Header :**
- headers:
```json
    {
        "Authorization": "Bearer token"
    }
```

## Endpoint:
`POST: /api/v1/words-collection/:id`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| theme_id | number | true  | theme id of the theme that the words collection belong to |
| language_code | string | true  | determine the language is used for words collection |
| words_list |  | {word: string, difficulty: string}[]  | the words list is used to insert into this words collection |

### Response:
* Success
```json
{
    "id": 7,
    "theme_id": 1,
    "language_code": "en",
    "creator_id": 4,
    "is_created_by_system": false
}
```

** Example
```json
{
    "id": number,
    "theme_id": number,
    "language_code": string,
    "creator_id": number,
    "is_created_by_system": boolean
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
- 404: Not found
- 400: Bad Request
- 500: Internal server error