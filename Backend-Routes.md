# HTML
* `GET / StaticPagesController#root`
# API Endpoints

## `users`
* GET /api/users/user - returns the user's information
* GET /api/users/route
* POST /api/users - sign up

## `session`
* POST /api/session - log in
* DELETE /api/session - log out

## `routes`
* POST /api/route - creates a users route

## `friends`
* GET /api/friends/:id - return the friends information
* POST /api/friend/:id - add friend to account
* DELETE /api/friend - delete a users current friend

## `comments`
* POST /api/comments - create a comment
* PATCH /api/comment/:id - edit users own comment

## `status`
* GET /api/status - return users status'
* POST /api/status - creates a status
