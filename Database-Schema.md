
# Users
| Column name | Date type | Details |
|------------ |-----------|---------|
| id | int | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| img_url| string | 
| bio| text | 
| hashed_password|integer| not null| 
|created_at |timestamp|
|updated_at |timestamp|


# Tweets
| Column name | Date type | Details |
|-------------|-----------|---------|
| id | int | not null, primary key |
| user_id | int | not null |
| img_url | string | 
|tweet |text|not null|
|created_at |timestamp|
|updated_at |timestamp|

* user_id references Users table

# Comments
| Column name | Date type | Details |
|-------------|-----------|---------|
|id |int|not null, primary key|
|user_id|int|not null|
|tweet_id|int|not null|
|comment|text|not null|
|created_at |timestamp|
|updated_at |timestamp|

* user_id references Users table
* tweet_id references Tweets table

# Likes
| Column name | Date type | Details |
|-------------|-----------|---------|
|id |int|not null, primary key|
|user_id|int|not null|
|tweet_id|int|not null|
|created_at |timestamp|
|updated_at |timestamp|

* user_id references Users table
* tweet_id references Tweets table



