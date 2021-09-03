# Database Schema

## `users`

| **column_name**  | **datatype** | **details**               |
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

| **column_name **  |**datatype**| **detail  **                   |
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

| **column_name**  | **datatype** | **detail**            |
|------------------|--------------|-----------------------|
| `id`             | integer      | not null, primary key |
| `liked_id`       | integer      | not null, foreign key |
| `liked_type`     | string       | not null, foreign key |
| `created_at`     | datetime     | not null              |
| `updated_at`     | datatime     | not null              |

* index on `[:photo_id, :user_id], unique: true`
* `liked_id` can reference a `image` or `gallery`
* `liked_type` will be a string on "image" or "gallery" as a polymorphic association where a user can like

## `follows`

| **column_name**  | **datatype** | **detail**            |
|------------------|--------------|-----------------------|
| `id`             | integer      | not null, primary key |
| `follower_id`    | integer      | not null, foreign key |
| `uploader_id`    | integer      | not null, foreign key |
| `created_at`     | datetime     | not null              |
| `updated_at`     | datetime     | not null              |



* `uploader_id, follower_id` references `user` in user table

## `galleries`

| **column_name**  | **datatype** | **detail**            |
|------------------|--------------|-----------------------|
| `id`             | integer      | not null,primary key  |
| `title`          | string       | not null              |
| `description`    | string       | not null              |
| `user_id`        | integer      | not null, foreign key |
| `created_at`     | datetime     | not null              |
| `updated_at`     | datetime     | not null              |

* `user_id` references `user` in user table