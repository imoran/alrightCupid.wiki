### Users

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| first_name         | integer       | not null, primary key    |
| username           | string        | not null, indexed, unique|
| latitude           | float         | not null, indexed        |
| longitude          | float         | not null, indexed        |
| zipcode            | integer       | not null, indexed        |
| age                | integer       | not null, indexed        |
| gender             | string        | not null, indexed        |
| location           | string        | not null                 |
| city               | string        | not null                 |
| state              | string        | not null                 |
| orientation        | string        | not null, indexed        |
| image_url          | string        | not null                 |
| password_digest    | string        | not null                 |
| session_token      | string        | not null, indexed, unique|


### Questions

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| category           | string        | not null                 |
| title              | string        | not null                 |


### Answers

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| question_id        | integer       | not null, indexed        |
| response           | string        | not null                 |  
  
 
### Question_Responses

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| question_id        | integer       | not null, indexed        |
| user_id            | integer       | not null                 |  
| answer_id          | integer       | not null                 |  

### Descriptions

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| title              | string        | not null, indexed        |


### Description_Responses

| column name        | data type     | details                  |
| ------------       |:-------------:| -----------------------: |
| id                 | integer       | not null, primary key    |
| description_id     | integer       | not null, indexed        |
| user_id            | integer       | not null, indexed        |
| response           | text          |                          |
