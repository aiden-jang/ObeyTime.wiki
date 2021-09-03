# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up
* `POST /api/users` - returns a user's profile

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `restaurants`
* `GET /api/restaurants` - returns relevant restaurants (filtered by `data`/`params`)
* `GET /api/restaurants/:id` - returns a restaurant

### `reservations`
* `GET /api/reservations` - returns (both previous/upcoming) reservations relevant to users.
* `POST /api/reservations` - creates a reservation
* `PATCH /api/reservations/:id` - edit an upcoming reservation
* `DELETE /api/reservations/:id` - cancel an upcoming reservation

### `reviews`
* `GET /api/reviews` - returns reviews relevant to restaurants or users
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - delete a review

### `favorites`
* `GET /api/favorites` - returns favorite restaurants relevant to users
* `POST /api/favorites` - creates a favorite restaurant
* `DELETE /api/favorites/:id` - delete a favorite restaurant
