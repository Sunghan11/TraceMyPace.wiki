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
        * `CommentIndexItem`
    * `UserDashboard`
      * `RoutesIndex`
        * `RouteIndexItem`
     
* `/routes`
  * `RoutesStatus`
  * `Comments`
* `/friends`
  * `FriendsIndex`  
* `/dashboard`
  * `RoutesIndex`
  
  


