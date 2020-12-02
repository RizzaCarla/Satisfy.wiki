# Satisfy Schema

## Song
| Column     | Data Type | Validations/Constraints    |
|------------|-----------|----------------------------|
| id         | integer   | not null, primary key      |
| song_title | string    | not null, indexed, present |
| total_time | integer   | not null, indexed, present |
| album_id   | integer   | not null, indexed, present |
| created_at | datetime  | not null                   |
| updated_at | datetime  | not null                   |

## Album
| Column           | Data Type | Validations/Constraints    |
|------------------|-----------|----------------------------|
| id               | integer   | not null, primary key      |
| album_title      | string    | not null, indexed, present |
| total_album_time | integer   | not null, indexed, present |
| artist_id        | integer   | not null, indexed, present |
| created_at       | datetime  | not null                   |
| updated_at       | datetime  | not null                   |