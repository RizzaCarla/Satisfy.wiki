# Satisfy Schema

## User
| Column          | Data Type | Validations/Constraints            |
|-----------------|-----------|------------------------------------|
| id              | integer   | not null, primary key              |
| username        | string    | not null, indexed, present, unique |
| email           | string    | not null, indexed, present, unique |
| session_token   | string    | not null, indexed, present, unique |
| playlist_id     | integer   | not null, indexed, present         |
| password_digest | string    | not null, present                  |
| image_url       | string    | not null, present                  |
| creator         | boolean   | not null, inclusion in true/false  |
| created_at      | datetime  | not null                           |
| updated_at      | datetime  | not null                           |
* index on username, presence: true, unique: true
* index on email, presence: true, unique: true
* index on session_token, presence: true, unique: true
* index on playlist_id, presence: true
* creator checks whether a user is an artist/content creator or a normal user
  * This boolean can also differentiate between a verified artist/content creator vs a fake account.
* playlist_id references the playlist the user owns

## Artist
| Column          | Data Type | Validations/Constraints            |
|-----------------|-----------|------------------------------------|
| id              | integer   | not null, primary key              |
| artist_name     | string    | not null                           |
| user_id         | string    | not null                           |
| created_at      | datetime  | not null                           |
| updated_at      | datetime  | not null                           |
* artist_name references the stage name of the artist.
* user_id references the artist's user account
* users who are creators should have access to artist columns
* artist has one user account

## Record Labels
| Column         | Data Type | Validations/Constraints      | 
|----------------|-----------|------------------------------|
| id             | integer   | not null, primary key        |
| album_id       | integer   | not null, indexed, present   |
| artist_id      | integer   | not null, indexed, present   |
* Record Labels table creates has many associations between album and artist
  * artists has many albums through record labels
  * albums has many artists through record labels

## Album
| Column           | Data Type | Validations/Constraints    |
|------------------|-----------|----------------------------|
| id               | integer   | not null, primary key      |
| album_title      | string    | not null, indexed, present |
| total_album_time | integer   | not null, indexed, present |
| song_id          | integer   | not null, indexed, present |
| image_url        | string    | not null, present          |
| created_at       | datetime  | not null                   |
| updated_at       | datetime  | not null                   |
* index on album_title, presence: true
* index on total_album_time, presence: true
  * total_album_time will be in seconds
* index on song_id, presence: true

## Song
| Column          | Data Type | Validations/Constraints    |
|-----------------|-----------|----------------------------|
| id              | integer   | not null, primary key      |
| song_title      | string    | not null, indexed, present |
| total_song_time | integer   | not null, indexed, present |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |
* index on song_title, presence: true
* index on total_song_time, presence: true
* index on album_id, presence: true
* total_song_time will be in seconds
* Song will inherit album's image_url

## Likes
| Column         | Data Type | Validations/Constraints      | 
|----------------|-----------|------------------------------|
| id             | integer   | not null, primary key        |
| song_id       | integer   | not null, indexed, present   |
| playlist_id      | integer   | not null, indexed, present   |
* Likes create has many associations between playlists and songs
  * artists has many albums through record labels
  * albums has many artists through record labels

## Playlist
| Column         | Data Type | Validations/Constraints            | 
|----------------|-----------|------------------------------------|
| id             | integer   | not null, primary key              |
| liked_album_id | integer   | not null, indexed, present, unique |
| liked_song_id  | integer   | not null, indexed, present, unique |
* liked_album_id references an album liked by a user
  * when album is liked, the playlist should populate all the songs of the album inside the new/current playlist.
* liked_song_id references songs liked by a user
* index on [:liked_album_id, :user_id], unique: true
* index on [:liked_song_id, :user_id], unique: true
  * We don't need a separate index for liked_album_id or liked_song_id from user_id because the first index adds it for us.

