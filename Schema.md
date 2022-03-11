# Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `number_tag`      | integer   | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `username`, `session_token`, and `email` are all indexed and unique
* uniqueness constraint on the index of `[:username, :number_tag]`
* `has_many servers`
* `has_many posts`
* `has_many messages`

## `servers`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `owner_id`   | string    | not null, foreign key, indexed |
| `name`       | string    | not null                       |
| `public`     | boolean   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `belongs_to owner`
* uniqueness constraint on the index of `[:owner_id, :name]`

