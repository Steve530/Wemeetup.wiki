# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed groups and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `groups`
+ `GET /api/groups` - returns relevant groups (filtered by `data`/`params`)
+ `GET /api/groups/:id` - returns group
+ `POST /api/groups` - creates a group
+ `PATCH /api/groups/:id` - edit a group
+ `DELETE /api/groups/:id` - remove a group

### `follows`
+ `POST /api/groups/:group_id/likes` - follow a group
+ `DELETE /api/groups/:group_id/likes` - unfollow a group

### `events`
+ `GET /api/events` - returns relevant events (filtered by `data`/`params`)
+ `GET /api/events/:id` - returns event
+ `POST /api/events` - creates a event
+ `PATCH /api/events/:id` - edit a event
+ `DELETE /api/events/:id` - remove a event
Note: likes does not include a `GET` route because we will have these routes render the `api/groups/show.json.jbuilder` view. See [Sample State](sample-state).