## HTML
* `GET /` - `server`

## API Endpoints
### `session`
* `POST /api/session` - login user
* `DELETE /api/session` - logout user

### `users`
* `GET /api/users` - get a user
* `POST /api/users` - make a user
* `DELETE /api/users` - delete a user

### `groups`
* `GET /api/groups` - get user groups
* `POST /api/groups` - make a group
* `DELETE /api/groups` - delete a group

### `companies`
* `GET /api/companies` - get user companies
* `POST /api/companies` - make a company
* `DELETE /api/companies` - delete a company

### `posts`
* `GET /api/posts` - get user posts
* `POST /api/posts` - create a post
* `DELETE /api/posts` - delete a post

### `comments`
* `GET /api/comments` - get user comments 
* `POST /api/comments` - create a comment
* `DELETE /api/comments` - delete a comment

### `replies`
* `GET /api/replies` - get user replies
* `POST /api/replies` - create a reply
* `DELETE /api/replies` - delete a reply

### `likes`
* `GET /api/likes` - retrieve user likes
* `POST /api/likes` - create a like
* `DELETE /api/likes` - remove a like
* `UPDATE /api/likes` - change emote of like 

### `connections`
* `GET /api/connections` - retrieve all connections
* `POST /api/connections` - connect to user / group / company
* `DELETE /api/connections` - delete connection to user/ group / company

### `profile`
* `GET /api/profile` - get profile
* `PATCH /api/profile` - edit profile

### `jobs`
* `GET /api/jobs` - gets job feed
* `PATCH /api/jobs` - hide jobs
* `DELETE /api/jobs` - clear search

### `mynetwork` ?
* `GET /api/my_network` - gets your network feed
* `DELETE /api/my_network` - remove network feed

### `messaging`
* `GET /api/messaging` - gets chat logs
* `POST /api/messaging` - create new chat room
* `DELETE /api/messaging` - delete chat room

### `notification`
* `GET /api/notification` - gets notifications
* `PATCH /api/notification` - hides notifications
* `DELETE /api/notification` - deletes notifications
