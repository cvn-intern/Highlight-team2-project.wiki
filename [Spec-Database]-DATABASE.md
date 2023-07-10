[**Database specification**](#_page0_x72.00_y246.64)

1. [**Room**](#_page1_x72.00_y448.98)
1. [**RoomUser**](#_page2_x72.00_y511.82)
1. [**User**](#_page3_x72.00_y86.55)
1. [**RoomRound**](#_page3_x72.00_y379.44)
1. [**Word**](#_page3_x72.00_y650.32)
1. [**Theme**](#_page4_x72.00_y243.34)
1. [**Language**](#_page4_x72.00_y426.58)
1. [**UserWord**](#_page4_x72.00_y426.58)

# <a name="_page0_x72.00_y246.64"></a>Database specification

My team chooses Postgres to store data for my project. Postgres is a relationship database. We use pgAdmin to manage postgres.

The database has 7 tables:

- Room
- RoomUser
- RoomRound
- User
- Word
- Theme
- Language
- UserWord

The diagram of my designed database:





![Untitled Diagram drawio (5)](https://github.com/cvn-intern/Highlight-team2-project/assets/82590115/2fcae981-504c-4ff0-becd-cf6a2c5b1253)



## 1. Room

<a name="_page1_x72.00_y448.98"></a>Columns description:



|Column|type|description|
| - | - | - |
|id (Primary key)|integer|unique identifier for each room|
|max\_player|integer|the maximum player in one room can join|
|host (Foreign key)|integer|unique identifier who creates this room.|
|theme(Foreign key)|integer|unique identifier theme which the host chose|
|number\_of\_round|integer|the number of rounds will play in this room.|
|time\_per\_round|integer|the time for each round|
|level|integer|diffculty level. Default: 0. (0: easy, 1: medium, 2: hard)|
|language (Foreign key)|string|the main language will apply in this room.|
|is_public|boolean|public or private room (true: public, false: private)|
|code\_room|string|unique identifier for each room.|
|thumbnail|string|default is the thumbnail of theme|
|created\_at|date|room creation time|
|updated\_at|date|room updation time|

## 2. RoomUser

<a name="_page2_x72.00_y511.82"></a> 

|Column|type|description|
| - | - | - |
|id\_room (Primary key)|integer|unique identifier for each room|
|id\_user (Primary key)|integer|unique identifier for each player joining this room|
|round|integer|round number|
|score|integer|scores the player gets during the round|
|total_score|integer|total score from round 1 to current round|
|answered\_at|date|the time player answer correctly|
|is_corrected|boolean|tick to know user's |

## 3. User

<a name="_page3_x72.00_y86.55"></a> 

|Column|type|description|
| - | - | - |
|id (Primary key)|integer|unique identifier for each user|
|avatar|string|the url to user’s avatar|
|nickname|string|the display name when user plays game|
|language (Foreign key)|string|the main language of user|
|created\_at|date|the time when user creates account|
|updated\_at|date|the time when user updates their profile|
|is\_login|boolean|indentify this user logined or guest. Default: false -> guest, true -> user logined|

## 4. RoomRound

<a name="_page3_x72.00_y379.44"></a> 

|Column|type|description|
| - | - | - |
|id\_room (Primary key)|integer|unique identifier for each room|
|round (Primary key)|integer|round number|
|word|integer|key answer in this round|
|start\_time|date|the time when the round started|
|end\_time|date|the time when the round ended|
|painter (Foreign key)|integer|the user who become a painter in current round|
|next\_painter (Foreign key)|integer|the user who become a painter in next round|

## 5. Word

<a name="_page3_x72.00_y650.32"></a> 

|Column|type|description|
| - | - | - |
|id (Primary key)|integer|unique identifier for each word|
|word|string|word (Constraint: 2<= word.length)|
|theme (Foreign key)|string|word belong what topic|
|source\_language|string|this word from what nation|
|level|integer|diffculty level. Default: 0. (0: easy, 1: medium, 2: hard)|

## 6. Theme

<a name="_page4_x72.00_y243.34"></a> 

|Column|type|description|
| - | - | - |
|id|integer|unique identifier for each topic|
|name|string|the name of topic (Constraint: 2<= word.length)|
|thumbail|string|thumbnail to describe theme|

## 7. Language

<a name="_page4_x72.00_y426.58"></a> 

|Column|type|description|
| - | - | - |
|code (Primary key)|string|unique identifier for each language|
|name|string|the name of language|

## 8. UserWord

<a name="_page4_x72.00_y426.58"></a> 

|Column|type|description|
| - | - | - |
|id (Primary key)|integer|unique identifier for each word|
|word|string|word (Constraint: 2<= word.length)|
|topic (Foreign key)|string|word belong what topic|
|source\_language|string|this word from what nation|
|creator (Foreign key)|integer|unique identifier for each user|
|level|integer|diffculty level. Default: 0. (0: easy, 1: medium, 2: hard)|
|created_at|integer|the time creation|
|updated_at|integer|the time updation|