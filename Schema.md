### Users

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| username           | string        | not null, indexed, unique|
| password_digest    | string        | not null                 |
| session_token      | string        | not null, indexed, unique|



### User

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| name               | string        | not null                 |
| location           | string        | not null                 |
| image_url          | string        | not null, indexed        |        
| age                | integer       | not null                 |
| match_percentage   | string        | null true                |


### Questions

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| user_id            | integer       | not null, indexed        |
| category           | string        | not null                 |
| title              | string        | not null                 |
| body               | string        | not null                 |


### Matches

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| user_id            | integer       | not null, indexed        |
| category           | string        | not null                 |
| title              | string        | not null                 |
| body               | string        | not null                 |



