# Postgres Database Schema
`users`
------
| column name| data type| details|
| ------------- |-------------| -----|
| `id`| integer |not null, primary key|
| `username`| string |not null, indexed|
| `password_digest` | string |not null|
| `session_token`| string |not null, indexed, unique|
- index on `username, unique: true`
- index on `session_token`, unique: true
- `has_one cart`
- 'has_one game_library`
- `has_many reviews`

`games`
------
| column name| data type| details|
| ------------- |-------------| -----|
| `id`| integer |not null, primary key|
| `name`| string|not null|
| `price`| float|not null|
| `genre_1`| text|not null|
| `genre_2`| text||
| `short_detail`| text|not null|
| `extended_detail`| text| not null|
- index on `name, unique: true`
- `has_many reviews`

`game_library`
------
| column name| data type| details|
| ------------- |-------------| -----|
| `id`| integer` |not null, primary key|
| `user_id`| integer |not null, foreign key|
| `game_id`| integer |not null, foreign key|
- `user_id` references `user`
- `game_id` references `game`
- `has_many games`
- `belongs_to user`


`cart`
------
| column name| data type| details|
| ------------- |-------------| -----|
| `id`| integer |not null, primary key|
| `user_id`| integer |not null, foreign key|
| `game_id`| integer |not null, foreign key|
- `user_id` references `user`
- `game_id` references `game`
- `has_many games`
- `belongs_to user`

`reviews`
------
| column name| data type| details|
| ------------- |-------------| -----|
| `id`| integer |not null, primary key|
| `user_id`| integer |not null, foreign key|
| `game_id`| integer |not null, foreign key|
| `recommend`| boolean|not null|
| `description`| text|not null|
- `user_id` references `user`
- `game_id` references `game`
- `belongs_to game`
- `belongs_to user`




















