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

# Shows
get: /new-show-form
post: /new-show-form
get: /shows  
# shows/:showId
get: /shows/:showId


# watchlists
get: /user/:userId/watchlist
get: /user/:userId/watchlist/:watchlistId
get: /user/:userId/watchlist/edit


# reviews
get: /review/new/:showId
post: /shows/:showId
get: /review/:reviewId


