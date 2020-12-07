## `HTML`
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user's library
* `POST /api/users` - sign up
### `sessions`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `mainPlaylist`
* `GET /api/mainPlaylist` - returns mainPlaylist
* `PATCH /api/mainPlaylist/` - edit a mainPlaylist
### `otherPlaylists`
* `GET /api/otherplaylists` - returns relevant otherplaylists (filtered by data/params)
* `GET /api/otherplaylists/:id` - returns the otherplaylist
* `POST /api/otherplaylists` - creates new otherplaylist
* `PATCH /api/otherplaylists/:id` - edits the otherplaylist
* `DELETE /api/otherplaylists/:id` - removes the otherplaylist
### `songs`
* `GET /api/songs` - returns relevant song (filtered by data/params)
* `GET /api/songs/:id` - returns song
### `albums`
* `GET /api/albums` - returns relevant album (filtered by data/params)
* `GET /api/albums/:id` - returns album
### `artists`
* `GET /api/artists` - returns relevant artist (filtered by data/params)
* `GET /api/artists/:id` - returns artist
### `mainPlaylistLikes`
* `POST /api/mainPlaylistLikes` - creates new mainPlaylistLike
* `PATCH /api/mainPlaylistLikes/:id` - edits the mainPlaylistLike
* `DELETE /api/mainPlaylistLikes/:id` - removes the mainPlaylistLike
### `otherPlaylistLikes`
* `POST /api/otherPlaylistLikes` - creates new otherPlaylistLike
* `PATCH /api/otherPlaylistLikes/:id` - edits the otherPlaylistLike
* `DELETE /api/otherPlaylistLikes/:id` - removes the otherPlaylistLike
### `searches`
* `GET /api/searches` - returns empty (filtered by data/params)
  * Bonus: returns genres
* `GET /api/searches/${search_value}` - returns artist