# Get words collections

## Summary:
This API is used to get all rooms by type (your themes, official themes, language)
This API is used to get rooms at rooms page

### **Header :**
- headers:
```json
    {
        "Authorization": "Bearer token"
    }
```

## Endpoint:
`POST: /api/v1/words-collection?type=0&language_code=vi`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| type | enum(0, 1, 2) | true  | what kind of words collection you want to get, 0 is all, 1 is yours and 2 is official ones |
| language_code | string | true  | language code of words collections you want to get |

### Response:
* Success
```json
[
    {
        "id": number,
        "creator_id": number,
        "language_code": string,
        "is_created_by_system": boolean,
        "theme_name": string,
        "theme_thumbnail": string,
        "created_at": string,
        "updated_at": string
    }
]
```

** Example
```json
[
    {
        "id": 1,
        "creator_id": 1,
        "language_code": "en",
        "is_created_by_system": true,
        "theme_name": "animal",
        "theme_thumbnail": "https://media.istockphoto.com/vectors/animal-circle-pattern-vector-id175606088?k=6&m=175606088&s=170667a&w=0&h=h8NFINyj_616W34sy_2bSq7s_NfVQhOzJHiU6p1NkGc=",
        "created_at": "2023-08-06T15:49:16.484Z",
        "updated_at": "2023-08-06T15:49:16.484Z"
    },
    {
        "id": 2,
        "creator_id": 1,
        "language_code": "en",
        "is_created_by_system": true,
        "theme_name": "games",
        "theme_thumbnail": "https://us.123rf.com/450wm/jemastock/jemastock1912/jemastock191220956/135481905-video-game-control-handle-icon-vector-illustration-design.jpg?ver=6",
        "created_at": "2023-08-06T15:49:16.484Z",
        "updated_at": "2023-08-06T15:49:16.484Z"
    },
    {
        "id": 3,
        "creator_id": 1,
        "language_code": "en",
        "is_created_by_system": true,
        "theme_name": "pokemon",
        "theme_thumbnail": "https://th.bing.com/th/id/R.c6303dd15997893f02348dafd1e4062f?rik=A7EjLrbq%2fokSaA&riu=http%3a%2f%2fjourneytojah.com%2fwp-content%2fuploads%2f2020%2f05%2fpokemon-3418266_640.png&ehk=QJMrwpN5aeIYlP%2fwAHNENVq8SBL2NHkwutmNxVUqb3k%3d&risl=&pid=ImgRaw&r=0",
        "created_at": "2023-08-06T15:49:16.484Z",
        "updated_at": "2023-08-06T15:49:16.484Z"
    },
    {
        "id": 4,
        "creator_id": 1,
        "language_code": "en",
        "is_created_by_system": true,
        "theme_name": "football club",
        "theme_thumbnail": "https://th.bing.com/th/id/R.1ce8d1d6ccc8ff539048b46f0051e997?rik=T81PNTHsJoitbw&pid=ImgRaw&r=0",
        "created_at": "2023-08-06T15:49:16.484Z",
        "updated_at": "2023-08-06T15:49:16.484Z"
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