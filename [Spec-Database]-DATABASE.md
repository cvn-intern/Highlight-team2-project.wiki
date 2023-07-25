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



![New DataBase](https://github.com/cvn-intern/Highlight-team2-project/assets/58035150/6d1cd64c-32ab-476c-a8b4-d53b3c9c0329)



## 1. Room
SQL code:
```
CREATE TABLE IF NOT EXISTS public.room
(
    id integer NOT NULL DEFAULT nextval('room_id_seq'::regclass),
    code_room character varying COLLATE pg_catalog."default" NOT NULL,
    time_per_round integer NOT NULL,
    number_of_round integer NOT NULL,
    thumbnail character varying COLLATE pg_catalog."default" NOT NULL,
    is_public boolean NOT NULL DEFAULT true,
    created_at timestamp without time zone NOT NULL DEFAULT '2023-07-11 16:01:32.099964'::timestamp without time zone,
    updated_at timestamp without time zone NOT NULL DEFAULT '2023-07-11 16:01:32.099964'::timestamp without time zone,
    host integer,
    theme integer,
    language character varying COLLATE pg_catalog."default",
    CONSTRAINT "PK_c6d46db005d623e691b2fbcba23" PRIMARY KEY (id),
    CONSTRAINT "UQ_3894204acc6f0e88fffb23c716e" UNIQUE (code_room),
    CONSTRAINT "FK_776cbbdc01be0f5c6f09feb33a2" FOREIGN KEY (language)
        REFERENCES public.language (code) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_9e30ca0f4ad804ada30b2ff8b5a" FOREIGN KEY (host)
        REFERENCES public."user" (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_d7a91e4337247916e2223cd6ae8" FOREIGN KEY (theme)
        REFERENCES public.theme (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)
```


<a name="_page1_x72.00_y448.98"></a>Columns description:



|Column|type|description|
| - | - | - |
|id (Primary key)|integer|unique identifier for each room|
|max\_player|integer|the maximum player in one room can join|
|host (Foreign key)|integer|identifier who creates this room.|
|theme(Foreign key)|integer|identifier theme which the host chose|
|number\_of\_round|integer|the number of rounds will play in this room.|
|time\_per\_round|integer|the time for each round|
|language (Foreign key)|string|the main language will apply in this room.|
|is_public|boolean|public or private room (true: public, false: private)|
|code\_room|string|unique identifier for each room.|
|thumbnail|string|default is the thumbnail of theme|
|created\_at|date|room creation time|
|updated\_at|date|room updation time|

## 2. RoomUser
SQL code:
```
CREATE TABLE IF NOT EXISTS public.roomuser
(
    id_room integer NOT NULL,
    id_user integer NOT NULL,
    score integer NOT NULL DEFAULT 0,
    answered_at timestamp without time zone,
    CONSTRAINT "PK_fe4dcb99dff8f6c34333e9d07d8" PRIMARY KEY (id_room, id_user),
    CONSTRAINT "FK_5e7cf018e967ae70ed7a15f4b6b" FOREIGN KEY (id_user)
        REFERENCES public."user" (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_f5eaa55ca6662caa1ceefdaab39" FOREIGN KEY (id_room)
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
    is_guest boolean NOT NULL DEFAULT false,
    provider user_provider_enum,
    id_provider character varying COLLATE pg_catalog."default",
    created_at timestamp without time zone NOT NULL DEFAULT '2023-07-12 08:22:44.594074'::timestamp without time zone,
    updated_at timestamp without time zone NOT NULL DEFAULT '2023-07-12 08:22:44.594074'::timestamp without time zone,
    language character varying COLLATE pg_catalog."default",
    CONSTRAINT "PK_cace4a159ff9f2512dd42373760" PRIMARY KEY (id),
    CONSTRAINT "FK_44e3d73b0a8324670f0fc1f57e1" FOREIGN KEY (language)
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
    id_room integer NOT NULL,
    current_round integer NOT NULL DEFAULT 1,
    word character varying COLLATE pg_catalog."default",
    started_at timestamp without time zone NOT NULL,
    ended_at timestamp without time zone NOT NULL,
    painter integer,
    next_painter integer,
    CONSTRAINT "PK_16e48d96fc6de1c428209526008" PRIMARY KEY (id_room),
    CONSTRAINT "FK_16e48d96fc6de1c428209526008" FOREIGN KEY (id_room)
        REFERENCES public.room (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_9f1cbc2efebf4e6f87cbe59090d" FOREIGN KEY (next_painter)
        REFERENCES public."user" (id) MATCH SIMPLE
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
    level word_level_enum NOT NULL DEFAULT '0'::word_level_enum,
    theme integer,
    source_language character varying COLLATE pg_catalog."default",
    CONSTRAINT "PK_ad026d65e30f80b7056ca31f666" PRIMARY KEY (id),
    CONSTRAINT "FK_131cad354fca12faed791930849" FOREIGN KEY (source_language)
        REFERENCES public.language (code) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_585357ed7cdfb5612b9d314c8a0" FOREIGN KEY (theme)
        REFERENCES public.theme (id) MATCH SIMPLE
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

## 8. UserWord
SQL code:
```
CREATE TABLE IF NOT EXISTS public.userword
(
    id integer NOT NULL DEFAULT nextval('userword_id_seq'::regclass),
    word character varying COLLATE pg_catalog."default" NOT NULL,
    level userword_level_enum NOT NULL DEFAULT '0'::userword_level_enum,
    created_at timestamp without time zone NOT NULL DEFAULT '2023-07-12 08:22:44.594074'::timestamp without time zone,
    updated_at timestamp without time zone NOT NULL DEFAULT '2023-07-12 08:22:44.594074'::timestamp without time zone,
    theme integer,
    source_language character varying COLLATE pg_catalog."default",
    creator integer,
    CONSTRAINT "PK_da4b2d12e0659ee368e152c248e" PRIMARY KEY (id),
    CONSTRAINT "FK_44665fd63467514a480d0b016d1" FOREIGN KEY (theme)
        REFERENCES public.theme (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_4cce6b03d4264e1a2ad39392a58" FOREIGN KEY (creator)
        REFERENCES public."user" (id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT "FK_ac30cb4af41c761b0db59b476fe" FOREIGN KEY (source_language)
        REFERENCES public.language (code) MATCH SIMPLE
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