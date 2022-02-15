# MVP List

Description Here


## 1. Splash
This page will have login and signup forms and will not allow a user to access the rest of the site without first logging in. 
*  GET /


## 2. Auth/USERS
Users can sign up, log in, and log in as demo.
* GET /signup
* POST /signup
* GET /login
* POST /login


## 3. Tweets 
* GET/tweets: gets all tweets
* GET/tweets/:tweetId: gets single tweet
* POST/tweets: creates a new tweet
* PUT/tweets/:tweetId: edits a tweet
* DELETE/tweets/:tweetId: deletes a tweet and associated comments 


## 4. Comments 
* GET/comments/:commentId: gets single comment
* POST/comments: creates a new comment
* PUT/comments/:commentId: edits a comment
* DELETE/comments/:commentId: deletes a comment

## 5. Search
* GET/search: gets all tweets with terms from search
