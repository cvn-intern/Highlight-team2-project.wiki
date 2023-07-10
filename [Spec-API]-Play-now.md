## Play now API

## Summary

These APIs used for logging quicky and joining in the game randomly. 

## Endpoint 1
`POST: /api/v1/auth/quicklogin`


### Request:
| inputs| type    | required | description |
|-----------|----------|----------|----------|
| nickname| string| true | player's display name|
| avatar | string| false| player's avatar

**Constraints:**
<ul>  
<li>nickname: { minLength: 5, maxLength: 20 }</li>
</ul>

### Request:
<ul>  
<li>Success</li>
</ul>

````
	 {

        "statusCode ": 200,

        "success": true,

        "message": "Room founded. Let's play",
        
        "data": {
			"user": {
				  "id": ".....",
				  "nickname": ".....",
			      "avatar": "......",	
			      "token": "......",
			      "is_login": false
			},
        }
    }
````

<ul>  
<li>Failed</li>
</ul>

````
	 {

        "statusCode ": "40*",

        "success": false,

        "error": "....."
     }
````

## Endpoint 2
`GET: /api/v1/rooms/playnow`


### Request:
| header| type    | required | description |
|-----------|----------|----------|----------|
| Authorization| string| true | JWT token|

### Request:
<ul>  
<li>Success</li>
</ul>

````
	 {

        "statusCode ": 200,

        "success": true,

        "message": "Room founded. Let's play",
        
        "data": {
			"room": {
					"id": "...",
					"code": "...",
					"thumbnail": "...",
					"max_player: "...",
					"current_players_count": "...",
					"language: "....",
					"max_round": "....",
					"current_round: "....",
					"list_of_players": [
						....
					],
					....
			}
        }
    }
````

<ul>  
<li>Failed</li>
</ul>

````
	 {

        "statusCode ": "40*",

        "success": false,

        "error": "....."
     }
````
### Status code:
<ul>  
<li>2xx: the request was successfully received, understood, and accepted</li>
<li>4xx: the request contains bad syntax or cannot be fulfilled</li>
<li>5xx: the server failed to fulfil an apparently valid request</li>
</ul>