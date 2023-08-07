# Get default avatars of system

## Summary:
This API is used to get default avatars  of system

### **Header :**
- headers:
```json
    {

        "Authorization": "Bearer token"

    }
```

## Endpoint:
`POST: /api/v1/users/avatars`

### Request:

### Response:
* Success
```json
[Array<string>]
```

** Example
```json
[
    "http://localhost:3000/avatars/deer.png",
    "http://localhost:3000/avatars/dinosaur.png",
    "http://localhost:3000/avatars/giraffe.png",
    "http://localhost:3000/avatars/koala.png",
    "http://localhost:3000/avatars/meerkat.png",
    "http://localhost:3000/avatars/panda.png",
    "http://localhost:3000/avatars/puffer-fish.png",
    "http://localhost:3000/avatars/sea-lion.png",
    "http://localhost:3000/avatars/walrus.png",
    "http://localhost:3000/avatars/wolf.png"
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
- 403: Forbidden
- 400: Bad Request
- 500: Internal server error