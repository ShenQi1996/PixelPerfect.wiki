## # HTML
***

 * `GET / StaticPagesController `

## API Endpoints
***

### `users`
 * `GET /api/user/:id` - return a single user's infromation
 * `PPST /api/users` - sign up a new user, and return current user infromation
 * `PATCH /api/users/:id` - edit a user's infromation

### `session`
***

* `POST /api/session` - log in - return the crrent user
* `DELETE /api/session` - log out

### `pictures`
***

 * `GET /api/pictures/:id` - return a the pictures
 * `GET /api/pictures` - return all the pictures
 * `PATCH /api/pictures/:id` - edit a picture's infromation
 * `DELETE /api/pictures/:id` - delete a picture
 
### `pictures`
***

 *`POST /api/users/:user_id/follows` - follow a user
 * `DELETE /api/follow/:id` - unfollow a user

### `galleries`
*** 

 * `GET /api/galleries/:id` - return a the gallerie
 * `GET /api/galleries` - return all the galleries
 * `PATCH /api/galleries/:id` - edit a gallerie's infromation
 * `DELETE /api/galleries/:id` - delete a gallerie
 * `GET /api/galleries/owner_id` - return the user that owns that gallerie

### `likes `
*** 

 * `GET /api/users/:user_id/likes` - returns pictures the user liked
 * `POST /api/liked_photo_id/likes` - like a picture
 * `DELETE /api/likes/:id` - unlike a picture 
 
