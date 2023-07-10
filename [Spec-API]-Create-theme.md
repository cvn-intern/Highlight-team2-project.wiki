# Create theme page API

## Summary:
This API is used to create a new theme 

## Endpoint:
`POST: /api/v1/room/creator/theme`

### Request:
| params    | type    | required | description |
|-----------|----------|----------|----------|
| user_id | string | true | id of user |
| theme_id | number | true | id of the theme that is created by the official |
| words | array[string] | true | list of guess words |

### Response:
* Success
```
  {

        "statusCode ": 200,

        "success": true,

        "message": "You have created a new theme successfully"

        "data": {
  	 	  "theme": {
			     "theme_id": number
		             "theme_name": string,
		             "theme_thumnail": file,
			 },
                  "user_words": [
				{
				  "word_id": number
				  "word": string
  				  "level": number
				},
				...
			      ]		  	
                }

}
```
* Failed
```
   {

        "statusCode ": 400,

        "success": false,

        "error": "..."

    }
```

### Status code:
* 200: The request is successfully
* 400: Bad request
* 500: Internal server error