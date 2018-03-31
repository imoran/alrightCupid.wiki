### Users

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| username           | string        | not null, indexed, unique|
| location           | string        | not null, indexed, unique|
| age                | integer       | not null                 |
| image_url          | string        | not null                 |
| password_digest    | string        | not null                 |
| session_token      | string        | not null, indexed, unique|


### Questions

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| category           | string        | not null                 |
| title              | string        | not null                 |


### Messaging

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| sender_id          | integer       | not null, indexed        |
| receiver_id        | integer       | not null                 |
| content            | string        | not null                 |
| timestamp          | integer       | not null                 |
| read_status        | boolean       | not null, indexed        |     


### Answers

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| question_id        | integer       | not null, indexed        |
| title              | string        | not null                 |  
  
 
### Question_Responses

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| question_id        | integer       | not null, indexed        |
| user_id            | string        | not null                 |  
| response           | string        | not null                 |  

