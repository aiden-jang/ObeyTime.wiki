# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `restaurants`
* `GET /api/restaurants` - returns relevant restaurants (filtered by `data`/`params`)
* `GET /api/restaurants/:id` - returns a restaurant

### `reviews`
* `GET api/reviews` - returns reviews relevant to restaurants or users
* `POST api/reviews` - creates a review
* `PATCH api/reviews/:id` - edit a review
* `DELETE api/reviews/:id` - delete a review

### `reservations`
* `GET api/reservations` - returns (both previous/upcoming) reservations relevant to users.
* `POST api/reservations` - creates a reservation
* `PATCH api/reservations/:id` - edit a reservation
* `DELETE api/reservations/:id` - cancel a reservation

### `favorites`

