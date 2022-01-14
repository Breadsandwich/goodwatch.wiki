# API Routes
# Watchlist
A logged in user can update or delete their watchlist without causing a refresh/redirect.
* `PUT /users/:userId/watchlists/edit`
* `DELETE /users/:userId/watchlists/edit`

# watch status
A logged in user can update their watch status on a show without causing a refresh/redirect.
* `PATCH /shows/:id/has-watched`
* `PATCH /shows/:id/wants-to-watch`