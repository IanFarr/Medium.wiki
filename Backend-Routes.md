# Backend Routes

## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed articles
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `articles`
* `GET /api/articles` - returns relevant articles
* `GET /api/articles/:id` - returns specific article (along with relevant likes and comments)
* `POST /api/articles` - create an article
* `PATCH /api/articles/:id` - edit an article
* `DELETE /api/articles/:id` - delete an article

### `likes`
* `POST /api/likes` - like an article
* `DELETE /api/likes/:id` - unlike an article