# Satisfy Schema (Under Construction)

## `user`
| **Column**        | **Data Type** | **Validations/Constraints**        |
|-------------------|---------------|------------------------------------|
| `id`              | integer       | not null, primary key              |
| `username`        | string        | not null, indexed, present, unique |
| `email`           | string        | not null, indexed, present, unique |
| `session_token`   | string        | not null, indexed, present, unique |
| `password_digest` | string        | not null, present                  |
| `image_url`       | string        | not null, present                  |
| `creator`         | boolean       | not null, inclusion in true/false  |
| `created_at`      | datetime      | not null                           |
| `updated_at`      | datetime      | not null                           |

* `creator` checks whether a user is an artist or a normal user
  * This boolean can also differentiate between a verified artist vs a fake account.
* `has_many`: playlists
* `has_many`: likes
* `has one`: artist_persona
* `has_many`: liked_playlists `through`: likes `source`: playlist
* `has_many`: liked_album_playlist `through`: liked_songs_playlist `source`: album (UNSURE)
  * when an album is liked, the playlist should populate all the songs of the album inside the new/current playlist.
* `has_many`: liked_songs_playlist `through`: likes `source`: song

## `artist`
| **Column**          | **Data Type** | **Validations/Constraints**            |
|-------------------|-----------|------------------------------------|
| `id`              | integer   | not null, primary key              |
| `artist_name`     | string    | not null                           |
| `user_id`         | string    | not null                           |
| `created_at`      | datetime  | not null                           |
| `updated_at`      | datetime  | not null                           |

* `artist_name` references the stage name of the artist.
* `belongs_to`: one_user
* `has_many`: albums
* `has_many`: collaborations
* `has_many`: songs `through`: albums
* `has_many`: songs `through:` collaborations


## `collaborations`
| **Column**         | **Data Type** | **Validations/Constraints**      | 
|------------------|-----------|------------------------------|
| `id`             | integer   | not null, primary key        |
| `song_id`        | integer   | not null, indexed, present   |
| `artist_id`      | integer   | not null, indexed, present   |
| `album_id`       | integer   | not null, indexed, present   |

* `belongs_to`: artist
* `belongs_to`: song
* `belongs_to`: album

## `album`
| **Column**           | **Data Type** | **Validations/Constraints**    |
|--------------------|-----------|----------------------------|
| `id`               | integer   | not null, primary key      |
| `album_title`      | string    | not null, indexed, present |
| `total_album_time` | integer   | not null, indexed, present |
| `artist_id`        | integer   | not null, indexed, present |
| `image_url`        | string    | not null, present          |
| `created_at`       | datetime  | not null                   |
| `updated_at`       | datetime  | not null                   |

* `total_album_time` will be in seconds
* `album_title` references the album name
* `has_many`: songs
* `has_many`: likes
* `has_many`: collaborations
* `belongs_to`: artist
* `has_many`: joint_albums `through`: collaborations

## `song`
| **Column**          | **Data Type** | **Validations/Constraints**    |
|-----------------|-----------|----------------------------|
| `id`              | integer   | not null, primary key      |
| `album_id`        | string    | not null, indexed, present |
| `song_title`      | string    | not null, indexed, present |
| `total_song_time` | integer   | not null, indexed, present |
| `created_at`      | datetime  | not null                   |
| `updated_at`      | datetime  | not null                   |

* `has_many`: likes
* `has_many`: collaborations
* `has_many`: featured_artists `through:` collaborations
* `belongs_to`: album
* `song_title` references the song name
* `total_song_time` will be in seconds
* Song will inherit album's `image_url`

## `likes`
| **Column**             | **Data Type** | **Validations/Constraints**      |
|----------------------|-----------|------------------------------|
| `id`                   | integer   | not null, primary key        |
| `liked_song_id`        | integer   | not null, indexed, present   |
| `liked_playlist_id`    | integer   | not null, indexed, present   |
| `liked_album_id`       | integer   | not null, indexed, present   |
| `user_id`              | integer   | not null, indexed, present   |

* `belongs_to`: playlist
* `belongs_to`: song
* `belongs_to`: album
* `belongs_to`: user

## `playlist`
| **Column**         | **Data Type** | **Validations/Constraints**            |
|----------------|-----------|------------------------------------|
| `id`           | integer   | not null, primary key              |
| `total_length` | integer   | not null, present                  |
| `playlist_name`| integer   | not null, present                  |
| `author_id`    | integer   | not null, indexed, present, unique |
* `belongs_to`: user
* `has_many`: likes
* `has_many`: songs `through`: likes
* `total_length` references the length of all the songs in the playlist combined.

