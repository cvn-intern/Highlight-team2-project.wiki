# Create room page API

## Summary:
This API is used to join available room quickly

## Constraint
User logined

### **Header :**
- headers:
```json
    {

        "Authorization": "Bearer token"

    }
```

## Endpoint:
`POST: /api/v1/rooms/quick-play`

### Request:

### Response:
* Success
```json
string
```

** Example
```json
"UL2NAGK_4"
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
    "response": "Can not found available room!",
    "status": 404,
    "message": "Can not found available room!"
}
```

Response codes:
- 200: OK
- 404: Not found
- 400: Bad Request
- 500: Internal server error