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
* `has one`: artist_persona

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


## `record_labels`
| **Column**         | **Data Type** | **Validations/Constraints**      | 
|------------------|-----------|------------------------------|
| `id`             | integer   | not null, primary key        |
| `album_id`       | integer   | not null, indexed, present   |
| `artist_id`      | integer   | not null, indexed, present   |

* `record_labels` table creates has many associations between album and artist
  * `has_many`: albums `through:` `record_labels`
  * `has_many`: artists `through:` `record_labels`

## `album`
| **Column**           | **Data Type** | **Validations/Constraints**    |
|--------------------|-----------|----------------------------|
| `id`               | integer   | not null, primary key      |
| `album_title`      | string    | not null, indexed, present |
| `total_album_time` | integer   | not null, indexed, present |
| `song_id`          | integer   | not null, indexed, present |
| `image_url`        | string    | not null, present          |
| `created_at`       | datetime  | not null                   |
| `updated_at`       | datetime  | not null                   |

* total_album_time will be in seconds
* `has_many`: songs
* `has_many`: 
* `belongs_to`: artist

## `song`
| **Column**          | **Data Type** | **Validations/Constraints**    |
|-----------------|-----------|----------------------------|
| id              | integer   | not null, primary key      |
| song_title      | string    | not null, indexed, present |
| total_song_time | integer   | not null, indexed, present |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |

* total_song_time will be in seconds
* Song will inherit album's image_url

## `likes`
| **Column**             | **Data Type** | **Validations/Constraints**      |
|----------------------|-----------|------------------------------|
| id                   | integer   | not null, primary key        |
| liked_song_id        | integer   | not null, indexed, present   |
| playlist_id          | integer   | not null, indexed, present   |
| liked_album_id       | integer   | not null, indexed, present   |

* when album is liked, the playlist should populate all the songs of the album inside the new/current playlist.

## `playlist`
| **Column**         | **Data Type** | **Validations/Constraints**            |
|----------------|-----------|------------------------------------|
| id             | integer   | not null, primary key              |
| `author_id`    | integer   | not null, indexed, present, unique |
* `belongs_to`: user
