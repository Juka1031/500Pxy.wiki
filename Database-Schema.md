# Database Schema

## `Users`

| column name      | datatype | details                   |
|------------------|----------|---------------------------|
| `id`             | integer  | not null, primary key     |
| `username`       | string   | not null, indexed, unique |
| `email`          | string   | not null, indexed, unique |
| `birthday`       | integer  |                           |
| `age`            | integer  | not null                  |
| `password_digest`| string   | not null                  |
| `session_token`  | string   | not null, indexed, unique |
| `created_at`     | datetime | not null                  |
| `updated_at`     | datetime | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true



## `Images`

| column name   | datatype | detail                |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `title`       | string   | not null              |
| `description` | string   |                       |
| `author_id`   | integer  | not null, foreign key |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |

* `author_id` references `user`


## `Likes`

| column name  | datatype | detail                |
|--------------|----------|-----------------------|
| `id`         | integer  | not null, primary key |
| `user_id`    | integer  | not null, foreign key |
| `image_id`   | integer  | not null, foreign key |
| `created_at` | datetime | not null              |
| `updated_at` | datatime | not null              |

* index on `[:photo_id, :user_id], unique: true`
* `user_id` references `user`
* `image_id` references `image`

## `Follows`

| column name  | datatype | detail                |
|--------------|----------|-----------------------|
| `id`         | integer  | not null, primary key |
| `user_id`    | integer  | not null, foreign key |
| `author_id`  | integer  | not null, foreign key |
| `created_at` | datetime | not null              |
| `updated_at` | datetime | not null              |


* index on `[:author_id, :user_id], unique: true`
* `user_id` references `user`
* `author_id` references `user`

## `Gallery`

| column name  | datatype | detail                |
|--------------|----------|-----------------------|
| `id`         | integer  | not null,primary key  |
| `user_id`    | integer  | not null, foreign key |
| `created_at` | datetime | not null              |
| `updated_at` | datetime | not null              |

* `user_id` references `user`