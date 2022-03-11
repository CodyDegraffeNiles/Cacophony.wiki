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
| `owner_id`   | integer   | not null, foreign key, indexed |
| `name`       | string    | not null                       |
| `public`     | boolean   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `belongs_to owner` and `owner_id` indexed
* `has_many channels` 
* uniqueness constraint on the index of `[:owner_id, :name]`, so that an individual does not own two servers of the same name

## `channels` 

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `server_id`  | integer   | not null, foreign key, indexed |
| `name`       | string    | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* uniqueness constraint on the index of `[:server_id, :name]`, so there are no duplicate channels in a server.
* `belongs_to server` and `server_id` indexed

## `messages`

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `server_id`         | integer   | not null, foreign key, indexed |
| `channel_id`        | integer   | indexed, foreign key           |
| `author_id`         | integer   | not null, foreign key, indexed |
| `body`              | string    | not null                       |
| `parent_message_id` | integer   | foreign_key, indexed           |
| `created_at`        | datetime  | not null                      |
| `updated_at`        | datetime  | not null                       |

* `belongs_to server` and `server_id` indexed
* `belongs_to author` and `author_id` indexed
* optionally `belongs_to channel` and `channel_id` indexed
* optionally `belongs_to parent_message` and `parent_message_id indexed

* `direct messages`

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `private_server_id` | integer   | not null, foreign key, indexed |
| `author_id`         | integer   | not null, foreign key, indexed |
| `body`              | string    | not null                       |
| `parent_message_id` | integer   | foreign_key,                   |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |




