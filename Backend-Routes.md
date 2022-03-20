# Backend Routes

## HTML

* `Get/` - `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns the user information of displayed servers and for the user search feature
* `GET /api/users/:user_id` - returns a specific user
* `PATCH /api/users/:user_id` - edits a specific user
* `DELETE /api/users/:user_id` - delete a specific user
* `POST /api/users` - sign up

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `servers`
* `GET /api/servers` = returns servers (filtered by `data/params`)
* `GET /api/servers/:server_id` - returns a server
* `POST /api/servers` - creates a server
* `PATCH /api/servers/:server_id` - edit a server
* `DELETE /api/servers/:server_id` - delete a server

### `channels`
* `POST /api/channels` - create a channel
* `DELETE /api/channels/:channel_id` - delete a channel
* `PATCH /api/channels/:channel_id` - edit a channel

### `messages` 
* `POST /api/messages` - post a message
* `DELETE /api/messages/:message_id` - delete a message

### `dm_servers`
* `GET /api/dm_servers` - returns dm_server (filtered by `data/params`)
* `GET /api/dm_servers/:server_id` - returns a dm_server
* `POST /api/dm_servers` - create a dm_server
* `PATCH /api/dm_servers/:server_id` - edit a dm_server
* `DELETE /api/dm_servers/:server_id` - delete a dm_server

### `dm_messages` 
* `POST /api/dm_messages` - post a dm_message
* `DELETE /api/dm_messages/:message_id` - delete a dm_message

### `friendships`
* `POST /api/friendships` - create a friendship
* `DELETE /api/friendships/:friendship_id` - delete a friendship
* `PATCH /api/friendships/:friendship_id` - edit a friendship(convert from pending to active)
