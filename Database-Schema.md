# Database Schema

## `users`

| **column name**  | **datatype** | **details**               |
|------------------|--------------|---------------------------|
| `id`             | integer      | not null, primary key     |
| `username`       | string       | not null, indexed, unique |
| `email`          | string       | not null, indexed, unique |
| `birthday`       | integer      |                           |
| `age`            | integer      | not null                  |
| `password_digest`| string       | not null                  |
| `session_token`  | string       | not null, indexed, unique |
| `created_at`     | datetime     | not null                  |
| `updated_at`     | datetime     | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`



## `images`

| **column name **  |**datatype**| **detail  **                   |
|-------------------|------------|--------------------------------|
| `id`              | integer    | not null, primary key          |
| `title`           | string     | not null                       |
| `description`     | string     |                                |
| `gallery_id`      | integer    |                                |
| `uploader_id`     | integer    | not null, foreign key, indexed |
| `created_at`      | datetime   | not null                       |
| `updated_at`      | datetime   | not null                       |

* `uploader_id` references `user` in user table


## `likes`

| **column name**  | **datatype** | **detail**            |
|------------------|--------------|-----------------------|
| `id`             | integer      | not null, primary key |
| `liker_id`       | integer      | not null, foreign key |
| `image_id`       | integer      | not null, foreign key |
| `created_at`     | datetime     | not null              |
| `updated_at`     | datatime     | not null              |

* index on `[:photo_id, :user_id], unique: true`
* `user_id` references `user` in user table
* `image_id` references `image` in image table

## `follows`

| **column name**  | **datatype** | **detail**            |
|------------------|--------------|-----------------------|
| `id`             | integer      | not null, primary key |
| `follower_id`    | integer      | not null, foreign key |
| `uploader_id`    | integer      | not null, foreign key |
| `created_at`     | datetime     | not null              |
| `updated_at`     | datetime     | not null              |



* `uploader_id, follower_id` references `user` in user table

## `galleries`

| **column name**  | **datatype** | **detail**            |
|------------------|--------------|-----------------------|
| `id`             | integer      | not null,primary key  |
| `title`          | string       | not null              |
| `description`    | string       | not null              |
| `user_id`        | integer      | not null, foreign key |
| `created_at`     | datetime     | not null              |
| `updated_at`     | datetime     | not null              |

* `user_id` references `user` in user table