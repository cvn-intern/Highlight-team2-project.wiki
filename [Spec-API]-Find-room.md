## Find room API

## Summary

These APIs used for getting list of rooms and get specific room info which user selected.

## Endpoint 1: Get rooms list
`POST: /api/v1/rooms?searchKey={value}&language={value}&theme={value}&page={value}`

**Default**: `POST: /api/v1/rooms?searchKey=""&language="all"&theme="all"&page=1`

### Request:
| params| type    | required | description |
|-----------|----------|----------|----------|
| searchKey| string| false| search keyword used for finding rooms matched with their theme or code|
| language| string| false| filter rooms by word's language
| theme| string| true | filter rooms by specific theme|
| page| number| true| rooms pagination

**Constraints:**
<ul>  
<li>searchKey: { maxLength: 30 }</li>
<li>page: { isNumber: true, min: 1 }</li>
</ul>

### Request:
<ul>  
<li>Success</li>
</ul>

````
	 {

        "statusCode ": 200,

        "success": true,

        "message": "Rooms founded!",
        
        "data": {
	        "total_pages": "...",
	        "current_page: "...",
			"rooms": [
				{
					"id": "...",
					"code": "...",
					"thumbnail": "...",
					"max_player: "...",
					"current_players_count": "...",
					"language: "....",
					"max_round": "....",
					"current_round: "...."
				},
				....
			]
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

## Endpoint 2: Join a room
`POST: /api/v1/rooms/:roomId`

### Request:
| header| type    | required | description |
|-----------|----------|----------|----------|
| Authorization| string| true | JWT token|


| params| type    | required | description |
|-----------|----------|----------|----------|
| roomId| number| true| Room's id|

**Constraints:**
<ul>  
<li>roomId: { isNumber: true }</li>
</ul>

### Request:
<ul>  
<li>Success</li>
</ul>

````
	 {

        "statusCode ": 200,

        "success": true,

        "message": "Let's play!",
        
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