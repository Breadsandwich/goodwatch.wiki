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
This page displays the links to login, signup, and a container for discovering new shows.
* `get /`

# `/shows`
This page displays a catalog of shows with a navbar with a list of genres.
* `get: /new-show-form`
* `post: /new-show-form`
* `get: /shows ` 

# `shows/:showId`
This page displays a specific show unique to the show ID.
* `get: /shows/:showId`


# `/users/:userId/watchlists`
This will be inside our user's profile page. It is going to display a section with a list of our watchlists.
* `get: /users/:userId/watchlists`
* `get: /users/:userId/watchlists/:watchlistId`
* `get: /users/:userId/watchlists/edit`


# `/reviews`
This page is found through the `/shows/:showId` page after clicking a 'post a review' button. It allows the logged-in user to post their review on the show.
* `get: /reviews/new/:showId`
* `post: /shows/:showId`
* `get: /reviews/:reviewId`


