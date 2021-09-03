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
* `/my`
  * `ProfileNavBar`
* `/my/profile`
  * `ProfileComponent`
  * `ReservationIndex`
    * `ReservationIndexItem`
* `/my/favorites`
  * `FavoriteIndex`
    * `FavoriteIndexIndex`
* `/restaurants/:restaurantId`
  * `RestaurantComponent`
  * `ReviewComponent`
* `/reservations/:reservationId`
  * `ReservationComponent`
* `/reservations/new`
  * `ReservationForm`
---
### Modals
* Login
* Sign Up
* Search