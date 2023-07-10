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

## **Get room information**

### **Summary** : 

This API will change the room information

### **Endpoint** :

`GET: /api/v1/room/{id}`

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
| id | integer | true | id of the room |

### Response:
* Success
```
   {

        "statusCode ": 200,

        "success": true,

        "message": "Get room's information successfully",

        "data": {
            "id": "123456775432",
            "max_player": "levanteo@gmail.com",
            "host": "Le Van Teo",
            "theme": "123",
            "time_per_round": 60,
            "thumbnail": "https://cdn.discordapp.com/attachments/3271y48i12723184",
            "language": "english",
            "visibility": false,
            "code_room": "#$%#$FD234",
        }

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
- 200: Get successful
- 400: If the request is failed
- 401: If Unauthorised
- 500: If the server is down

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