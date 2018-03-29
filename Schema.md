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
| age                | integer       | not null                 |
| match_percentage   | string        | null true                |



