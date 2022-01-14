# API Routes
# Watchlist
A logged in user can update or delete their watchlist without causing a refresh/redirect.
* `POST /users/:userId/watchlists/edit`
* `DELETE /users/:userId/watchlists/edit`

# watch status
A logged in user can update their watch status on a show without causing a refresh/redirect.
* `PUT /shows/:id/has-watched`
* `PUT /shows/:id/wants-to-watch`