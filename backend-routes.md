# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - returns the user profile
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `restaurants`
* `GET /api/restaurants` - returns relevant restaurants (filtered by data/params)
* `GET /api/restaurants/:id` - returns chirp
* `POST /api/restaurants` - creates a restaurant

### `reviews`
* `POST api/reviews` - creates a review
* `PATCH api/reviews/:id` - edit a review
* `DELETE api/reviews/:id` - delete a review

### 'reservation'
* `POST api/reservations` - creates a reservation
* `PATCH api/reservations/:id` - edit a reservation
* `DELETE api/reservations/:id` - cancel a reservation

