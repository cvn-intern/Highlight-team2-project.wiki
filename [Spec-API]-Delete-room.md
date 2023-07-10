## **Delete room**

### **Summary** : 

This API will delete a section based on Id

### **Endpoint** :

`DELETE: /api/v1/room/{id}`

**Header :**

- headers:
```json
    {

        "Authorization": "Bearer token"

    }
```
### **Request Param** :

| **params** | **type** | **required** |
| --- | --- | --- |
| id | number | true |

### **Response** :

* Success:
```
    {

        "status_code": 200,

        "success" : true,

        "message": "Room successfully deleted"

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
### **Status code** :

- 200: If the request is successful
- 400: If the request is failed
- 401: If Unauthorized
- 500: If the server is down