# Postgres Database Schema
`users`
------
| column name| data type| details|
| ------------- |-------------| -----:|
| id| integer ||
| username| string||
| password_digest | string||
| session_token| string||

`games`
------
| column name| data type| details|
| ------------- |-------------| -----:|
| id| integer ||
| name| string||
| price| float||
| description| text||

`game_library`
------
| column name| data type| details|
| ------------- |-------------| -----:|
| id| integer ||
| user_id| integer ||
| game_id| integer ||

`cart`
------
| column name| data type| details|
| ------------- |-------------| -----:|
| id| integer ||
| user_id| integer ||
| game_id| integer ||

`reviews`
------
| column name| data type| details|
| ------------- |-------------| -----:|
| id| integer ||
| user_id| integer ||
| game_id| integer ||
| recommend| boolean||
| description| text||





















