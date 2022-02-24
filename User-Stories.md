## Tweets

- As a logged-in user, I want to be able to see tweets. (GET)
  - On the `/tweets` page:
     - I can create a tweet.(POST)
  - When I'm on the `/tweets/:id` page:
     - I want to be able to update/delete if I am the owner of the tweet.(PUT, DELETE)



## Comments
**View Comment**
- As a user, I want to be able to view all comments for all of the tweets in my feed.
-(GET) Acceptance Criteria:
- On the page for a specific tweet, there is a list of comments beneath the tweet. 
- In the list of comments, all of the comments for a tweet are displayed. 
- Each comment has the username of the author, the time posted, and the comment itself. 

**Create Comment**
- As a logged-in user, I want to be able to write a comment for a tweet (POST)

 
**Edit and Delete Comments**
- As a logged-in user, I want to be able to edit and delete any of my comments should I change my mind or want to fix a typo. (EDIT, DELETE)

## Authorization

- As a logged-in user I can create tweets, edit my tweets, delete my tweets, create comments on any post, edit my comments, and delete my comments. 

- As a logged-out user I can not create tweets, I cannot edit or delete tweets. I cannot create comments or edit or delete comments. 

- As a logged-out user I can see tweets and comments. I can also signup or log in. 

## Errors

- All PUT and POST routes have error handling with messages displayed if an error occurs. 


