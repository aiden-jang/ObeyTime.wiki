## Frontend Routes
### Componet Hiearchy
* `Root`
  * `App`
    * `Header`
    * [main_components]
    * `Footer`
### Componet Routes
* `/`
  * `main` 
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
  * `ReservationIndex`
* `/restaurants/:restaurantId`
  * `RestaurantComponent`
  * `ReviewComponent`
* `/reservations/:reservationId`
  * `ReservationComponent`
* `/reservations/new`
  * `ReservationForm`