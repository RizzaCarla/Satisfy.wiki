## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user's library
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `playlists`
* `GET /api/playlists` - returns relevant playlists (filtered by data/params)
* `GET /api/playlists/:id` - returns playlist
* `POST /api/playlists` - creates a playlist
* `PATCH /api/playlists/:id` - edit a playlist
* `DELETE /api/playlists/:id` - remove a playlist
### `songs`
* `GET /api/songs` - returns relevant song (filtered by data/params)
* `GET /api/songs/:id` - returns song
### `albums`
* `GET /api/albums` - returns relevant album (filtered by data/params)
* `GET /api/albums/:id` - returns album
### `artists`
* `GET /api/artists` - returns relevant artist (filtered by data/params)
* `GET /api/artists/:id` - returns artist
### `searches`
* `GET /api/searches` - returns empty (filtered by data/params)
  * Bonus: returns genres
* `GET /api/searches/${search_value}` - returns artist