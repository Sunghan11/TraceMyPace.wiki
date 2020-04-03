# HTML
* `GET / StaticPagesController#root`
# API Endpoints

## `users`
* GET /api/users/:id - returns the user's information (
* POST /api/users - sign up

## `session`
* POST /api/session - log in
* DELETE /api/session/:id - log out

## `routes`
* GET /api/routes - gets all routes
* POST /api/route - creates a users route
* GET /api/routes/:id - returns a route

## `friends`
* GET /api/friends/:id - return the friends information
* POST /api/friend/:id - add friend to account
* DELETE /api/friend/:id - delete a users current friend

## `comments`
* GET /api/comments/:id - returns comment
* POST /api/comments - create a comment
* PATCH /api/comment/:id - edit users own comment
* DELETE /api/comments/:id - deletes a comment


## `status`
* GET /api/status - return users status'
* POST /api/status - creates a status
* DELETE /api/status/:id - deletes a status
