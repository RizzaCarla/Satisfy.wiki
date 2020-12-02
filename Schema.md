# Satisfy Schema

## User
| Column          | Data Type | Validations/Constraints            |
|-----------------|-----------|------------------------------------|
| id              | integer   | not null, primary key              |
| username        | string    | not null, indexed, present, unique |
| email           | string    | not null, indexed, present, unique |
| session_token   | string    | not null, indexed, present, unique |
| image_url       | string    | not null, present                  |
| creator         | boolean   | not null, inclusion in true/false  |
| artist_name     | string    | not null                           |
| password_digest | string    | not null                           |
| created_at      | datetime  | not null                           |
| updated_at      | datetime  | not null                           |
* index on username, presence: true, unique: true
* index on email, presence: true, unique: true
* index on session_token, presence: true, unique: true
* creator checks whether a user is an artist/content creator or a normal user
  * This boolean can also differentiate between a verified artist/content creator vs a fake account.
* artist_name references the stage name of the artist.
  * If the user is a normal user, this column will be an empty string. 
  * If the user is an artist/content creator, this column will contain their stage name.

## Song
| Column          | Data Type | Validations/Constraints    |
|-----------------|-----------|----------------------------|
| id              | integer   | not null, primary key      |
| song_title      | string    | not null, indexed, present |
| total_song_time | integer   | not null, indexed, present |
| album_id        | integer   | not null, indexed, present |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |
* album_id references the album
* index on song_title, presence: true
* index on total_song_time, presence: true
* index on album_id, presence: true
* total_song_time will be in seconds
* Song will inherit album's image_url

## Album
| Column           | Data Type | Validations/Constraints    |
|------------------|-----------|----------------------------|
| id               | integer   | not null, primary key      |
| album_title      | string    | not null, indexed, present |
| total_album_time | integer   | not null, indexed, present |
| artist_id        | integer   | not null, indexed, present |
| image_url        | string    | not null, present          |
| created_at       | datetime  | not null                   |
| updated_at       | datetime  | not null                   |
* artist_id references the artist
* index on album_title, presence: true
* index on total_song_time, presence: true
* index on artist_id, presence: true
* total_album_time will be in seconds

## Likes

| Column         | Data Type | Validations/Constraints            | 
|----------------|-----------|------------------------------------|
| id             | integer   | not null, primary key              |
| user_id        | integer   | not null, indexed, present, unique |
| liked_album_id | integer   | not null, indexed, present, unique |
| liked_song_id  | integer   | not null, indexed, present, unique |
| playlist_id    | integer   | not null, indexed, present, unique |
| created_at     | datetime  | not null                           |
| updated_at     | datetime  | not null                           |
* user_id references users
* liked_album_id references albums liked by a user
* liked_song_id references songs liked by a user
* index on [:liked_album_id, :user_id], unique: true
* index on [:liked_song_id, :user_id], unique: true
  * We don't need a separate index for liked_album_id or liked_song_id from user_id because the first index adds it for us.

## Playlist
| Column         | Data Type | Validations/Constraints            | 
|----------------|-----------|------------------------------------|
| id             | integer   | not null, primary key              |
| owner_id       | integer   | not null, indexed, present         |
