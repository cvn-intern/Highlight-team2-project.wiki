# Get Words Collection Detail By ID

## Summary:
This api is used to get words collection information (including words list)

### **Header :**

## Endpoint:
`GET: /api/v1/words-collection/:id`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| id | number | true  | The id of the words collection we need to get detail information from  |

### Response:
* Success
```json
{
    "id": number,
    "theme_id": number,
    "creator_id": number,
    "language_code": string,
    "is_created_by_system": boolean,
    "created_at": string,
    "updated_at": string,
    "theme": {
        "id": number,
        "name": string,
        "thumbnail": string,
        "language_code": string
    },
    "words_list": [
        {
            "id": number,
            "word": string,
            "difficulty": "easy" | "medium" | "hard",
            "words_collection_id": number
        },
    ]
}
```

** Example
```json
{
    "id": 1,
    "theme_id": 1,
    "creator_id": 1,
    "language_code": "en",
    "is_created_by_system": true,
    "created_at": "2023-08-06T15:49:16.484Z",
    "updated_at": "2023-08-06T15:49:16.484Z",
    "theme": {
        "id": 1,
        "name": "animal",
        "thumbnail": "https://media.istockphoto.com/vectors/animal-circle-pattern-vector-id175606088?k=6&m=175606088&s=170667a&w=0&h=h8NFINyj_616W34sy_2bSq7s_NfVQhOzJHiU6p1NkGc=",
        "language_code": "en"
    },
    "words_list": [
        {
            "id": 1,
            "word": "dog",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 2,
            "word": "cat",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 3,
            "word": "bird",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 4,
            "word": "buffalo",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 5,
            "word": "chicken",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 6,
            "word": "dolphin",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 7,
            "word": "elephant",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 8,
            "word": "fox",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 9,
            "word": "frog",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 10,
            "word": "kangaroo",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 11,
            "word": "lion",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 12,
            "word": "monkey",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 13,
            "word": "penguin",
            "difficulty": "hard",
            "words_collection_id": 1
        },
        {
            "id": 14,
            "word": "whale",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 15,
            "word": "tiger",
            "difficulty": "easy",
            "words_collection_id": 1
        },
        {
            "id": 16,
            "word": "wolf",
            "difficulty": "easy",
            "words_collection_id": 1
        }
    ]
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
- 403: Forbidden
- 500: Internal server error