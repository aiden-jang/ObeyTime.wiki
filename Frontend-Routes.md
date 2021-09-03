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
* `/my`
  * `ProfileNavBar`
* `/my/profile`
  * `ProfileComponent`
  * `UpcomingReservationIndex`
    * `UpcomingReservationIndexItem`
  * `PastReservationIndex`
    * `PastReservationIndexItem`
* `/my/favorites`
  * `FavoriteIndex`
    * `FavoriteIndexIndex`


* `/restaurants/:restaurantId`
  * `RestaurantComponent`
  * `ReviewComponent`

* `/booking/:reservationId`
  * `ReservationForm`

## Modals
* Login
* Sign Up
* Search