[**Database specification**](#_page0_x72.00_y246.64)

1. [**Room**](#_page1_x72.00_y448.98)
1. [**RoomUser**](#_page2_x72.00_y511.82)
1. [**User**](#_page3_x72.00_y86.55)
1. [**RoomRound**](#_page3_x72.00_y379.44)
1. [**Word**](#_page3_x72.00_y650.32)
1. [**Theme**](#_page4_x72.00_y243.34)
1. [**Language**](#_page4_x72.00_y426.58)
1. [**Words Collection**](#_page4_x72.00_y426.58)

# <a name="_page0_x72.00_y246.64"></a>Database specification

My team chooses Postgres to store data for my project. Postgres is a relationship database. We use pgAdmin to manage postgres.

The database has 8 tables:

- Room
- RoomUser
- RoomRound
- User
- Word
- Theme
- Language
- UserWord

The diagram of my designed database:



![New DataBase](https://github.com/cvn-intern/Highlight-team2-project/assets/58035150/6d1cd64c-32ab-476c-a8b4-d53b3c9c0329)



## 1. Room
SQL code:
```
CREATE TABLE IF NOT EXISTS public.room
(
    id integer NOT NULL,
    code_room character varying COLLATE pg_catalog."default" NOT NULL,
    max_player integer,
    time_per_round integer NOT NULL,
    number_of_round integer NOT NULL,
    thumbnail character varying COLLATE pg_catalog."default" NOT NULL,
    is_public boolean NOT NULL DEFAULT true,
    created_at timestamp without time zone NOT NULL DEFAULT '2023-07-25 09:36:53.921238'::timestamp without time zone,
    updated_at timestamp without time zone NOT NULL DEFAULT '2023-07-25 09:36:53.921238'::timestamp without time zone,
    host_id integer,
    words_collection_id integer,
    language_code character varying COLLATE pg_catalog."default",
    CONSTRAINT "PK_c6d46db005d623e691b2fbcba23" PRIMARY KEY (id),
    CONSTRAINT "UQ_3894204acc6f0e88fffb23c716e" UNIQUE (code_room),
    CONSTRAINT "FK_4a3ecc80069b5e8c315d3a33b32" FOREIGN KEY (language_code)
        REFERENCES public.language (code) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_bd18dee6d0bc5caab60e8a704e5" FOREIGN KEY (host_id)
        REFERENCES public."user" (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_f1cc011dae2c842575672399d3d" FOREIGN KEY (words_collection_id)
        REFERENCES public.words_collection (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)
```


<a name="_page1_x72.00_y448.98"></a>Columns description:



|Column|type|description|
| - | - | - |
|id (Primary key)|integer|unique identifier for each room|
|max\_player|integer|the maximum player in one room can join|
|host\_id (Foreign key)|integer|identifier who creates this room.|
|words_collection_id\_id(Foreign key)|integer|identifier words collection which the host chose|
|number\_of\_round|integer|the number of rounds will play in this room.|
|time\_per\_round|integer|the time for each round|
|language\_code (Foreign key)|string|the main language will apply in this room.|
|is\_public|boolean|public or private room (true: public, false: private)|
|code\_room|string|unique identifier for each room.|
|thumbnail|string|default is the thumbnail of theme|
|created\_at|date|room creation time|
|updated\_at|date|room updation time|

## 2. RoomUser
SQL code:
```
CREATE TABLE IF NOT EXISTS public.roomuser
(
    room_id integer NOT NULL,
    user_id integer NOT NULL,
    score integer NOT NULL DEFAULT 0,
    answered_at timestamp without time zone,
    CONSTRAINT "PK_ed8cee3d4bf4f051f7098f02a09" PRIMARY KEY (room_id, user_id),
    CONSTRAINT "FK_162490c04bddc0c62cc2d903ddb" FOREIGN KEY (user_id)
        REFERENCES public."user" (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_d3f8d5f9984c1771b48c2040eee" FOREIGN KEY (room_id)
        REFERENCES public.room (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)
```

<a name="_page2_x72.00_y511.82"></a> 

|Column|type|description|
| - | - | - |
|id\_room (Primary key)|integer|identifier for each room|
|id\_user (Primary key)|integer|identifier for each player joining this room|
|score|integer|scores the player gets during the round|
|answered\_at|date|the time player answer correctly|

## 3. User
SQL code:
```
CREATE TABLE IF NOT EXISTS public."user"
(
    id integer NOT NULL DEFAULT nextval('user_id_seq'::regclass),
    avatar character varying COLLATE pg_catalog."default" NOT NULL,
    nickname character varying COLLATE pg_catalog."default" NOT NULL,
    is_guest boolean NOT NULL DEFAULT true,
    provider user_provider_enum,
    id_provider character varying COLLATE pg_catalog."default",
    created_at timestamp without time zone NOT NULL DEFAULT '2023-07-25 09:36:53.921238'::timestamp without time zone,
    updated_at timestamp without time zone NOT NULL DEFAULT '2023-07-25 09:36:53.921238'::timestamp without time zone,
    language_code character varying COLLATE pg_catalog."default",
    CONSTRAINT "PK_cace4a159ff9f2512dd42373760" PRIMARY KEY (id),
    CONSTRAINT "FK_1a4658671f0d0f7e5788c7954fc" FOREIGN KEY (language_code)
        REFERENCES public.language (code) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)
```

<a name="_page3_x72.00_y86.55"></a> 

|Column|type|description|
| - | - | - |
|id (Primary key)|integer|unique identifier for each user|
|avatar|string|the url to user’s avatar|
|is\_guest|boolean|identify this user logined or guest. Default: false -> guest, true -> user logined|
|provider|string|identify user login by facebook, google|
|id\_provider|string|id of account facebook or google|
|nickname|string|the display name when user plays game|
|language (Foreign key)|string|the main language of user|
|created\_at|date|the time when user creates account|
|updated\_at|date|the time when user updates their profile|

## 4. RoomRound
SQL code:
```
CREATE TABLE IF NOT EXISTS public.roomround
(
    room_id integer NOT NULL,
    current_round integer NOT NULL DEFAULT 1,
    word character varying COLLATE pg_catalog."default",
    started_at timestamp without time zone NOT NULL,
    ended_at timestamp without time zone NOT NULL,
    painter integer,
    next_painter integer,
    CONSTRAINT "PK_af86c5a12994958fe26a90cb5da" PRIMARY KEY (room_id),
    CONSTRAINT "FK_9f1cbc2efebf4e6f87cbe59090d" FOREIGN KEY (next_painter)
        REFERENCES public."user" (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_af86c5a12994958fe26a90cb5da" FOREIGN KEY (room_id)
        REFERENCES public.room (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_b3e48fce126db6ae4fcebbaad40" FOREIGN KEY (painter)
        REFERENCES public."user" (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)
```
<a name="_page3_x72.00_y379.44"></a> 

|Column|type|description|
| - | - | - |
|id\_room (Primary key)|integer|identifier for each room|
|current_round (Primary key)|integer|the current round number|
|word|string|key answer in this round|
|started\_at|date|the time when the round started|
|ended\_at|date|the time when the round ended|
|painter (Foreign key)|integer|the user who become a painter in current round|
|next\_painter (Foreign key)|integer|the user who become a painter in next round|

## 5. Word
SQL code:
```
CREATE TABLE IF NOT EXISTS public.word
(
    id integer NOT NULL DEFAULT nextval('word_id_seq'::regclass),
    word character varying COLLATE pg_catalog."default" NOT NULL,
    difficulty word_difficulty_enum NOT NULL DEFAULT 'easy'::word_difficulty_enum,
    words_collection_id integer,
    creator_id integer,
    CONSTRAINT "PK_ad026d65e30f80b7056ca31f666" PRIMARY KEY (id),
    CONSTRAINT "FK_1d497dfe859559796e239f0f161" FOREIGN KEY (creator_id)
        REFERENCES public."user" (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_f1fe227dbd2a8ce60794a906388" FOREIGN KEY (words_collection_id)
        REFERENCES public.words_collection (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)
```
<a name="_page3_x72.00_y650.32"></a> 

|Column|type|description|
| - | - | - |
|id (Primary key)|integer|unique identifier for each word|
|word|string|word (Constraint: 2<= word.length)|
|level|integer| enum [0,1,2]. Default: 0. (0: easy, 1: medium, 2: hard)|
|theme (Foreign key)|string|word belong what topic|
|source\_language (Foreign key)|string|this word from what nation|

## 6. Theme
SQL code:
```
CREATE TABLE IF NOT EXISTS public.theme
(
    id integer NOT NULL DEFAULT nextval('theme_id_seq'::regclass),
    name character varying COLLATE pg_catalog."default" NOT NULL,
    thumbnail character varying COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT "PK_c1934d0b4403bf10c1ab0c18166" PRIMARY KEY (id)
)

```

<a name="_page4_x72.00_y243.34"></a> 

|Column|type|description|
| - | - | - |
|id|integer|unique identifier for each topic|
|name|string|the name of topic (Constraint: 2<= name.length)|
|thumbail|string|thumbnail to describe theme|

## 7. Language
SQL code:
```
CREATE TABLE IF NOT EXISTS public.language
(
    code character varying COLLATE pg_catalog."default" NOT NULL,
    name character varying COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT "PK_465b3173cdddf0ac2d3fe73a33c" PRIMARY KEY (code)
)

```

<a name="_page4_x72.00_y426.58"></a> 

|Column|type|description|
| - | - | - |
|code (Primary key)|string|unique identifier for each language|
|name|string|the name of language|

## 8. Words Collection
SQL code:
```
CREATE TABLE IF NOT EXISTS public.words_collection
(
    id integer NOT NULL DEFAULT nextval('words_collection_id_seq'::regclass),
    is_created_by_system boolean NOT NULL DEFAULT false,
    created_at timestamp without time zone NOT NULL DEFAULT '2023-07-25 09:36:53.921238'::timestamp without time zone,
    updated_at timestamp without time zone NOT NULL DEFAULT '2023-07-25 09:36:53.921238'::timestamp without time zone,
    theme_id integer,
    CONSTRAINT "PK_f394eec17a3ea60401eb8650d35" PRIMARY KEY (id),
    CONSTRAINT "FK_2d5a486dbfc13e351c3bd7ee2e9" FOREIGN KEY (theme_id)
        REFERENCES public.theme (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)
```
<a name="_page4_x72.00_y426.58"></a> 

|Column|type|description|
| - | - | - |
|id (Primary key)|integer|unique identifier for each word|
|word|string|word (Constraint: 2<= word.length)|
|topic (Foreign key)|string|word belong what topic|
|source\_language (Foreign key)|string|this word from what nation|
|creator (Foreign key)|integer|identifier who creates this word|
|level|integer|diffculty level. Default: 0. (0: easy, 1: medium, 2: hard)|
|created_at|integer|the time creation|
|updated_at|integer|the time updation|