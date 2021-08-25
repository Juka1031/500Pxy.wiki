# Database Schema

## `Users`

| column name      | datatype | details                   |
|------------------|----------|---------------------------|
| `id`             | integer  | not null, primary key     |
| `username`       | string   | not null, indexed, unique |
| `email`          | string   | not null, indexed, unique |
| birthday         | integer  |                           |
| age              | integer  | not null                  |
| `password_digest | string   | not null                  |
| `session_token`  | string   | not null, indexed, unique |
| `created_at`     | datetime | not null                  |
| `updated_at`     | datetime | not null                  |