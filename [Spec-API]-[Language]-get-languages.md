# Get languages API

## Summary:
This API is used to get languages of system

### **Header :**

## Endpoint:
`GET: /api/v1/languages`

### Request:

### Response:
* Success
```json
[
    {
        "code": string,
        "name": string
    },
    ...
]
```

** Example
```json
[
    {
        "code": "af",
        "name": " Afrikaans"
    },
    {
        "code": "sq",
        "name": " Albanian"
    }
]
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

```
Response codes:
- 200: OK
- 400: Bad Request
- 403: Forbidden
- 500: Internal server error