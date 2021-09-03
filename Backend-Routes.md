# Backend Routes

## HTML

* `GET / StaticPagesController#root`

## API Endpoints
### `users`

* `GET /api/users/:id` user homepage, includes links to profile, galleries, follows
* `POST /api/users` new user signup

### `images`

* `GET /api/images/:id` page of the image which includes number of likes, title, description
* `POST /api/images` uploads a new image
* `PATCH /api/images/:id` allows editing of title, description
* `DELETE /api/images/:id` deletes an image and removes them from other users liked image gallery

### `likes`

* `POST /api/images/:id/like` likes an image
* `DELETE /api/images/:id/like` unlike an image

### `session`
* `POST /api/session` log in redirect to user homepage
* `DELETE api/session` log out

### `gallery`
* `GET /api/users/:user_id/gallery` each individual will have their own gallery which will include their own images as well as a liked gallery

### `follows`
* `POST /api/users/:user_id/follows` follow user
* `DELETE /api/follow/:id` unfollow user


