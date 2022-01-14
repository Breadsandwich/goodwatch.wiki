# User-facing routes 
## `/login`
### Log in page
This page displays a log in form


* `GET /login`
* `POST /login`

## `/signup`
### Sign up page
This page displays an account signup form
* `GET /login`
* `POST /login`

## `/`

# `/shows`
get: /new-show-form
post: /new-show-form
get: /shows  
# shows/:showId
* get: /shows/:showId


# `/watchlists`
* get: /users/:userId/watchlists
* get: /users/:userId/watchlists/:watchlistId
* get: /users/:userId/watchlists/edit


# `/reviews`
* get: /reviews/new/:showId
* post: /shows/:showId
* get: /reviews/:reviewId


