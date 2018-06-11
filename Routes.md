## Frontend Routes

* /login
* /signup - main homepage for users not logged in
* /feed - photo feed, homepage
* /user/:userId - user profile page/allows rendering of a modal that allows you to upload picture
* /user/:userId/pictures/:id - show users picture/ allows rendering of a modal that allows you to delete the picture or edit the caption if author


## API Endpoints

### users

* GET /api/users/:id - returns the users information
* POST /api/users - create a new user

### session
* POST /api/session - logs in the user
* DELETE /api/session - logs out the user

### pictures

* GET /api/pictures - returns all the pictures the user follows
* GET /api/users/:user_id/pictures/:id - returns the picture information
* POST /api/pictures - creates a new picture
* DELETE /api/pictures/:id - delete a picture
* PATCH /api/pictures/:id - edit a picture caption

### likes

* POST /api/pictures/:picture_id/likes - creates a like
* DELETE /api/pictures/:picture_id/likes - deletes a like

### follows

* GET /api/users/:user_id/follows - returns all followed users
* POST /api/users/:user_id/follows - follows an user
* DELETE /api/users/:user_id/follows -unfollows an user

### comments

* POST /api/pictures/:picture_id/comments - posts a comment
