# Postgres Database Schema
`users`
------
| column name| data type| details|
| ------------- |-------------| -----:|
| id| integer |not null, primary key|
| username| string |not null, indexed|
| password_digest | string |not null|
| session_token| string |not null, indexed, unique|

`games`
------
| column name| data type| details|
| ------------- |-------------| -----:|
| id| integer |not null, primary key|
| name| string|not null|
| price| float|not null|
| genre_1| text|not null|
| genre_2| text||
| short_detail| text|not null|
| extended_detail| text| not null|

`game_library`
------
| column name| data type| details|
| ------------- |-------------| -----:|
| id| integer |not null, primary key|
| user_id| integer |not null, foreign key|
| game_id| integer |not null, foreign key|

`cart`
------
| column name| data type| details|
| ------------- |-------------| -----:|
| id| integer |not null, primary key|
| user_id| integer |not null, foreign key|
| game_id| integer |not null, foreign key|

`reviews`
------
| column name| data type| details|
| ------------- |-------------| -----:|
| id| integer |not null, primary key|
| user_id| integer |not null, foreign key|
| game_id| integer |not null, foreign key|
| recommend| boolean|not null|
| description| text|not null|





















