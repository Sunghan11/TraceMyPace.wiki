### Components
* `Root`
  * `App`
    * `NavBar`
    * `Main Component`
    * `Footer`

### Routes
The following routes, defined in `App`, will render the main component and the components nested inside of that.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
    * `ActivityFeed`
      * `StatusIndex`
      * `Comments`
    * `UserDashboard`
      * `RoutesIndex`
* `/routes/create`
  * `RouteForm`
* `/friends`
  * `FriendsIndex`
  
  


