# Satisfy Schema

## `user`
| **Column**        | **Data Type** | **Validations/Constraints**        |
|-------------------|---------------|------------------------------------|
| `id`              | integer       | not null, primary key              |
| `username`        | string        | not null, indexed, present, unique |
| `email`           | string        | not null, indexed, present, unique |
| `session_token`   | string        | not null, indexed, present, unique |
| `password_digest` | string        | not null, present                  |
| `created_at`      | datetime      | not null                           |
| `updated_at`      | datetime      | not null                           |

* `has_one`: main_playlist
* `has_many`: other_playlists

## `artist`
| **Column**          | **Data Type** | **Validations/Constraints**            |
|-------------------|-----------|------------------------------------|
| `id`              | integer   | not null, primary key              |
| `artist_name`     | string    | not null, indexed, present, unique |
| `created_at`      | datetime  | not null                           |
| `updated_at`      | datetime  | not null                           |

* `artist_name` references the stage name of the artist.
* `has_many`: albums

## `album`
| **Column**           | **Data Type** | **Validations/Constraints**    |
|--------------------|-----------|----------------------------|
| `id`               | integer   | not null, primary key      |
| `album_title`      | string    | not null, indexed, present |
| `total_album_time` | integer   | not null, indexed, present |
| `artist_id`        | integer   | not null, indexed, present |
| `created_at`       | datetime  | not null                   |
| `updated_at`       | datetime  | not null                   |

* `total_album_time` will be in seconds
* `album_title` references the album name
* `belongs_to`: artist
* `has_many`: songs

## `song`
| **Column**            | **Data Type** | **Validations/Constraints**    |
|-------------------|-----------|----------------------------------------|
| `id`              | integer   | not null, primary key                  |
| `album_id`        | integer   | not null, indexed, present, unique     |
| `total_song_time` | integer   | not null, indexed, present             |
| `song_title`      | string    | not null, indexed, present             |
| `created_at`      | datetime  | not null                               |
| `updated_at`      | datetime  | not null                               |

* `has_many`: main_playlist_likes
* `has_many`: other_playlist_likes
* `belongs_to`: album
* `song_title` references the song name
* `total_song_time` will be in seconds


## `main_playlist_likes`
| **Column**            | **Data Type** | **Validations/Constraints**  |
|-----------------------|-----------|------------------------------|
| `id`                  | integer   | not null, primary key        |
| `main_liked_song_id`  | integer   | not null, indexed, present   |
| `main_playlist_id`    | integer   | not null, indexed, present   |

* `belongs_to`: main_playlist
* `belongs_to`: song

## `main_playlist`
| **Column**         | **Data Type** | **Validations/Constraints**            |
|----------------|-----------|------------------------------------|
| `id`           | integer   | not null, primary key              |
| `total_count`  | integer   | not null, indexed, present         |
| `playlist_name`| integer   | not null, indexed, present         |
| `author_id`    | integer   | not null, indexed, present, unique |
* `belongs_to`: user
* `has_many`: main_playlist_likes
* `has_many`: songs `through`: main_playlist_likes `source`: song
* `total_count` references the number of songs in the playlist

## `other_playlist_likes`
| **Column**            |**Data Type**| **Validations/Constraints**        |
|-----------------------|-----------|--------------------------------------|
| `id`                  | integer   | not null, primary key                |
| `other_liked_song_id` | integer   | not null, indexed, present, unique   |
| `other_playlist_id`   | integer   | not null, indexed, present, unique   |

* `belongs_to`: other_playlist
* `belongs_to`: song

## `other_playlist`
| **Column**     | **Data Type**| **Validations/Constraints**     |
|----------------|-----------|------------------------------------|
| `id`           | integer   | not null, primary key              |
| `total_count`  | integer   | not null, indexed, present         |
| `playlist_name`| integer   | not null, indexed, present         |
| `author_id`    | integer   | not null, indexed, present, unique |
* `belongs_to`: user
* `has_many`: other_playlist_likes
* `has_many`: songs `through`: other_playlist_likes `source`: song
* `total_count` references the number of songs in the playlist
---
Bonus Additions:
* These features will be added at another time!
Likes
* a user can like an album, but each song in the album will be liked instead.
  * in return, an album's songs will be added to the playlist.
* a user can like a playlist and the playlist will be shown on their playlist list
Artist:
* `has_many`: collaborations
* `has_many`: songs `through`: albums
* `has_many`: songs `through:` collaborations 
  * Enables featured artists

Albums:
* `has_many`: collaborations
* `has_many`: joint_albums `through`: collaborations
  * multiple artists in one album (ex. Christmas Classics Album)

Song:
* `has_many`: collaborations
* `has_many`: featured_artists `through:` collaborations

## `collaborations` (Joins Artists, Songs, Albums)
| **Column**       | **Data Type**|**Validations/Constraints**| 
|------------------|-----------|------------------------------|
| `id`             | integer   | not null, primary key        |
| `song_id`        | integer   | not null, indexed, present   |
| `artist_id`      | integer   | not null, indexed, present   |
| `album_id`       | integer   | not null, indexed, present   |

* `belongs_to`: artist
* `belongs_to`: song
* `belongs_to`: album
