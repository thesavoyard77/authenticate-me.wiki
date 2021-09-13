# Database Schema

## user

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| full_name   | Text        |     not null          |
| email       | text        |        not null       |
| password    | text, binary|        not null       |
| created_at  | timestamp   |        not null       |
| updated_at  | timestamp   |        not null       |


***
## property

| Column Name | Data Type   |        details        |   
| ----------- | ----------- |-----------------------|
| id          | integer     |not null, primary key  |
| name        | text        | unique, not null      |
| address     | text        |     not null          |
| user_id     | integer     | references user (id)  |
| description | text        |     not null          |
| price       | integer     |     not null          |
| created_at  | timestamp   |        not null       |
| updated_at  | timestamp   |        not null       |


***

## image

| Column Name | Data Type   |        details          |   
| ----------- | ----------- |-------------------------|
| id          | integer     |not null, primary key    |
| image_url   | text        | not null                |
| property_id | integer     |references property (id) |
| created_at  | timestamp   |         not null        |
| updated_at  | timestamp   |         not null        |


***

## reviews

| Column Name | Data Type   |        details           |   
| ----------- | ----------- |--------------------------|
| id          | integer     |not null, primary key     |
| user_id     | integer     | references user (id)     |
| property_id | integer     | references property (id) |
| start_date  | datetime    | not null                 |
| end_date    | datetime    | not null                 |
| total_price | integer     | not null                 |
| created_at  | timestamp   |          not null        |
| updated_at  | timestamp   |          not null        |

***

