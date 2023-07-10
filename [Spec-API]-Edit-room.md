# **Room Edit Page API**

## **Edit room information**

### **Summary** : 

This API will change the room information

**Endpoint** :

`UPDATE: /api/v1/room/update`

**Header :**

- headers:
```json
    {

        "Authorization": "Bearer token"

    }
```
### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| max_player | integer | true | maximum player that the room can accommodate |
| theme | string | true | id of theme that created or available |
| thumbnail | string | true | the photo of the theme |
| number_of_round | integer | true | the number of round in a game play |
| visibility | boolean | true | public or private to anyone |

### Response:
* Success
```
   {

        "statusCode ": 200,

        "success": true,

        "message": "You have changed a room's information successfully"

    }
```
* Failed
```
    {

        "success": false,

        "message": string,

        "statusCode": number

    }
```

Response codes:
- 201: Created successful
- 400: If the request is failed
- 401: If Unauthorised
- 500: If the server is down