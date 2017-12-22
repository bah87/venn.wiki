## Frontend Routes
* `/` - login
* `/` - signup
* `/feed` - all your friends' posts
* `/users/:userId` - user profile
* `/users/:userId/about` - user info
* `/user/:userId/friends` - user's friends

***
## API Endpoints
### session
* `POST /api/session` - login user
* `DELETE /api/session` - logout user

### users
* `GET /api/users` - retrieve users from search
* `GET /api/users/:userId` - returns user info to display on their profile
* `POST /api/users` - signup new user 
* `PATCH /api/users/:userId` - edit user profile
* `DELETE /api/users` - delete account

### feed
* `GET /api/feed` - retrieve all posts/comments of user and user's friends

### posts
* ``
* ``
* ``
* ``

### comments
* ``
* ``
* ``

### likes
* ``
* ``
* ``
* ``

### friendships
* ``
* ``
* ``
* ``

### notifications
* ``
* ``