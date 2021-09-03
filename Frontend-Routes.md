## Frontend Routes
### Componet Hiearchy
* `Root`
  * `App`
    * `NavBar`
      * Logo
      * Sign up/Sign in
      * Search/Search Bar
    * [main_components]
    * `Footer`
---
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