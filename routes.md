# Routes
## HTML
+ `Get /` `StaticPagesController#root`
## API Endpoints
### `users`
+ `POST /api/users`-sign up
### `tickets`
+ `GET /api/tickets`-gets the current users tickets
+ `POST /api/user/:userId/tickets`-user can post tickets for sale
+ `DELETE /api/user/:userId/tickets`-user can delete listings of tickets
### `sessions`
+ `POST /api/session`-log in
+ `DELETE /api/session`-log out
### `events`
+ `GET /api/events`-returns all events(will be filtered by `params`)
+ `GET /api/events/:id`-returns event
### `likes`
+ `POST /api/likes`-like an event
+ `DELETE /api/likes`-unlike an event

## Frontend Routes
+ `/login`
+ `/signup`
+ `/user/:userId`-user profile
+ `/events/:id`
+ `/tickets`-gets information on user's tickets