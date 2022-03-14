# Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `number_tag`      | string    | not null                  |
| `online`          | string    | not null                 |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `username`, `session_token`, and `email` are indexed and unique
* uniqueness constraint on the index of `[:username, :number_tag]`
* online indicates user's online status (offline, away, idle, online)
* `has_many servers`
* `has_many messages`
* `has_many direct_messages`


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
* `has_many messages`

## `messages`

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `channel_id`        | integer   | not null, indexed, foreign key |
| `author_id`         | integer   | not null, foreign key, indexed |
| `body`              | string    | not null                       |
| `parent_message_id` | integer   | foreign_key, indexed           |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* `belongs_to author` and `author_id` indexed
* `belongs_to channel` and `channel_id` indexed
* optionally `belongs_to parent_message` and `parent_message_id` indexed


## `server_memberships`
| column name                | data type | details                        |
|----------------------------|-----------|--------------------------------|
| `id`                       | integer   | not null, primary key          |
| `member_id`                | integer   | not null, foreign key, indexed |
| `server_id`                | integer   | not null, foreign key, indexed |
| `created_at`               | datetime  | not null                       |
| `updated_at`               | datetime  | not null                       |

* `member_id` refers to the `users` table and is indexed 
* `server_id` refers to the `servers` table and is indexed


## `dm_servers`
| column name                | data type | details                        |
|----------------------------|-----------|--------------------------------|
| `id`                       | integer   | not null, primary key          |
| `owner_id`                 | integer   | not null, foreign key, indexed |
| `created_at`               | datetime  | not null                       |
| `updated_at`               | datetime  | not null                       |

* `belongs_to owner` `owner_id` is indexed


## `dm_messages`

| column name                | data type | details                        |
|----------------------------|-----------|--------------------------------|
| `id`                       | integer   | not null, primary key          |
| `dm_server_id`             | integer   | not null, foreign key, indexed |
| `author_id`                | integer   | not null, foreign key, indexed |
| `body`                     | string    | not null                       |
| `parent_message_id`        | integer   | foreign_key                   |
| `created_at`               | datetime  | not null                       |
| `updated_at`               | datetime  | not null                       |

* `belongs_to dm_server` and `dm_server_id` indexed
* `belongs_to author` and `author_id` indexed
*  optionally `belongs_to parent_message` and `parent_message_id` indexed

## `dm_memberships`
| column name                | data type | details                        |
|----------------------------|-----------|--------------------------------|
| `id`                       | integer   | not null, primary key          |
| `member_id`                | integer   | not null, foreign key, indexed |
| `dm_server_id`             | integer   | not null, foreign key, indexed |
| `created_at`               | datetime  | not null                       |
| `updated_at`               | datetime  | not null                       |

* `member_id` refers to the `users` table and is indexed 
* `dm_server_id refers to the `dm_servers` table and is indexed

## `friendships`

| column name                | data type | details                        |
|----------------------------|-----------|--------------------------------|
| `id`                       | integer   | not null, primary key          |
| `user_id`                  | integer   | not null, foreign key, indexed |
| `friend_id`                | integer   | not null, foreign key, indexed |
| `status`                   | boolean   | not null                      |
| `created_at`               | datetime  | not null                       |
| `updated_at`               | datetime  | not null                       |

* `user_id` and `friend_id` both refer to the `users` table and are indexed
* `status` is a boolean that determines status of the friendship (false(pending), true(friends))
