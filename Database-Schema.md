
# Users
| Column name | Date type | Details |
|------------ |-----------|---------|
| id | int | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| imgUrl| string | 
| bio| text | 
| hashed_password|integer| not null| 
|createdAt |timestamp|
|updatedAt |timestamp|


# Tweets
| Column name | Date type | Details |
|-------------|-----------|---------|
| id | int | not null, primary key |
| userId | int | not null |
| imgUrl | string | 
|tweet |text|not null|
|createdAt |timestamp|
|updatedAt |timestamp|

* userId references Users table

# Comments
| Column name | Date type | Details |
|-------------|-----------|---------|
|id |int|not null, primary key|
|userId|int|not null|
|tweetId|int|not null|
|comment|text|not null|
|createdAt |timestamp|
|updatedAt |timestamp|

* userId references Users table
* tweetId references Tweets table

# Likes
| Column name | Date type | Details |
|-------------|-----------|---------|
|id |int|not null, primary key|
|userId|int|not null|
|tweetId|int|not null|
|createdAt |timestamp|
|updatedAt |timestamp|

* userId references Users table
* tweetId references Tweets table



