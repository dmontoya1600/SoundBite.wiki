
## Users

| column name    | data type | details          |
|----------------|-----------|------------------|
| id             | integer   | PK, Not Null     |
| userName       | varchar   | Not Null, unique |
| email          | varchar   | Not Null, unique |
| hashedPassword | varchar   | Not Null         |


## Comments 

| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | PK, Not Null |
| userId      | integer   | FK, Not null |
| soundBiteId | integer   | fk, Not null |
| body        | text      | Not Null     |
* userId references Users table
* soundBiteId references  soundBites table


## SoundBites
| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | PK, Not Null |
| userId      | integer   | FK, Not null |
| libraryId   | integer   | fk, Not null |
| url         | varchar   | Not Null     |
* userID references Users Table
* libraryId references Library Table


## Library 
| column name | data type | details      |
|-------------|-----------|--------------|
| id          | integer   | PK, Not Null |
| userId      | integer   | FK, Not null |
| title       | varchar   | Not Null     |
| imageUrl    | varchar   | Not Null     |
* userId references Users Table


## Subscription
| column name   | data type | details      |
|---------------|-----------|--------------|
| id            | integer   | PK, Not Null |
| userId        | integer   | FK, Not null |
| creatorUserId | integer   | FK, Not null |
* userId references Users Table
* createUserId references Users Table