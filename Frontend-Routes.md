# Frontend Routes
## Componet Hiearchy
* `Root`
  * `App`
    * `NavBar`
      * Logo
      * Sign up/Sign in
      * Search/Search Bar
    * [main_components]
    * `Footer`

## Component Routes
* `/`
  * `main`
* `/my/:userId`
  * `ProfileLinks`
* `/my/:userId/profile`
  * `ProfileComponent`
  * `UpcomingReservationIndex`
    * `UpcomingReservationIndexItem`
  * `PastReservationIndex`
    * `PastReservationIndexItem`
* `/my/:userId/favorites`
  * `FavoriteIndex`
    * `FavoriteIndexIndex`

* `/search`
  * `RestaurantsComponent`
  * `RestaurantFilterComponent`
  * `SearchComponent`
* `/restaurants/:restaurantId`
  * `RestaurantIndex`
  * `ReservationComponent`
  * `ReviewComponent`

* `/booking/:reservationId`
  * `ReservationForm`

## Modals
* Login
* Sign Up
* Search