# HTML
* `GET /` `StaticPagesController#root`
# API Endpoints
### `users`
   * `GET /api/users`
   * `POST /api/users`

### `session`
   * `POST /api/session`
   * `DELETE /api/session`

### `posts`
  * `GET /api/posts`
  * `GET /api/posts/:id`
  * `POST /api/posts`
  * `PATCH /api/posts/:id`
  * `DELETE /api/posts/:id`

### `likes`
  * `POST /api/posts/:post_id/likes`
  * `DELETE /api/posts/:post_id/likes`

### `comments`
  * `POST /api/posts/:post_id/comments`
  * `DELETE /api/posts/:post_id/comments`

