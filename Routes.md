## Frontend Routes

* /login
* /signup - main homepage for users not logged in
* /feed - photo feed, homepage
* /user/:userId - user profile page
* /user/:userId/pictures/new - create a new picture to share
* /user/:userId/pictures/:id - show users picture


## API Endpoints

### users

* GET /api/users/:id - returns the users information
* POST /api/users - create a new user

### session
* POST /api/session - logs in the user
* DELETE /api/session - logs out the user

### pictures
separate userid/ pictureid?
* GET /api/pictures - returns all the pictures the user follows
* GET /api/user/:id/picture/:id - returns the picture information
* POST /api/pictures - creates a new picture
* DELETE /api/picture/:id - delete a picture

### likes

* POST /api/picture/:id/likes - likes a like
* DELETE /api/picture/:id/likes - deletes a like

### follows

* GET /api/user/:id/follows - returns all followed users
* POST /api/user/:id/follows - follows an user
* DELETE /api/user/:id/follows -unfollows an user

### comments

* GET /api/picture/:id/comments - returns the comments for a picture
* POST /api/picture/:id/comments - posts a comment
* DELETE /api/picture/:id/comment/:id - deletes a comment

