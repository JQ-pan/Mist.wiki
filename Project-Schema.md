# Project Schema
## Users
| `column name`   |`data type`| `details`                 |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

- index on username, unique: true
- index on email, unique: true
- index on session_token: unique, true

## Games
| `column name`|`data type`| `details`                        |
|--------------|-----------|----------------------------------|
| id           | integer   | not null                         |
| title        | string    | not null, indexed                |
| description  | text      |                                  |
| developer    | string    | not null                         |
| publisher    | string    | not null                         |
| price        | integer   | not null                         |
| release_date | date      | not null                         |
| featured     | boolean   | not null, indexed, default false |
| created_at   | datetime  | not null                         |
| updated_at   | datetime  | not null                         |

- index on title
- index on featured, default false

## Cart
|`column name`|`data type`| `details`             |
|-------------|-----------|-----------------------|
| game_id     | integer   | not null, foreign key |
| buyer_id    | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

- joins table between users and games
- indexes on buyer_id and game_id, presence: true
- index on [buyer_id, game_id], presence: true, unique: true
- A user can only have a game once in the cart.

## Library
|`column name`|`data type`| `details`                      |
|-------------|-----------|--------------------------------|
| game_id     | integer   | not null, indexed, foreign key |
| owner_id    | integer   | not null, foreign key          |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

- joins table between users and games
- indexes on owner_id and game_id, presence: true
- index on [owner_id, game_id], presence: true, unique: true
- A user can only have a game once in the library.

## Reviews 
|`column name`|`data type`| `details`                      |
|-------------|-----------|--------------------------------|
| id          | integer   | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| game_id     | integer   | not null, indexed, foreign key |
| body        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
- indexes on author_id and game_id, presence: true
- index on [author_id, game_id], presence: true