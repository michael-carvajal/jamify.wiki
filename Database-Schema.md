![](https://i.imgur.com/v6GpyWF.png)

## `Users`

| column name      | data type | details                          |
|------------------|-----------|----------------------------------|
| id               | integer   | not null, primary key            |
| firstName        | string (20) | not null                         |
| lastName         | string (20) | not null                         |
| username         | string (20) | not null, unique, indexed        |
| email            | string (50) | not null, unique                 |
| hashed_password  | string (20) | not null                         |
| created_at       | datetime  | not null                         |
| updated_at       | datetime  | not null                         |

## `Songsheets`

| column name   | data type | details                          |
|---------------|-----------|----------------------------------|
| id            | integer   | not null, primary key            |
| title         | string (50) | not null                         |
| body          | string(1000) | not null                        |
| author_id     | integer   | not null, foreign key            |
| artist_id     | integer   | not null, foreign key            |
| album_id      | integer   | not null, foreign key            |
| song_name     | string (50) | not null                         |
| key           | string (20) | not null                         |
| version       | integer   | not null                         |
| created_at    | datetime  | not null                         |
| updated_at    | datetime  | not null                         |

**Associations:**
- A `Songsheet` belongs to an `Author` (User) based on `author_id`.
- A `Songsheet` belongs to an `Artist` based on `artist_id`.
- A `Songsheet` belongs to an `Album` based on `album_id`.

## `Setlists`

| column name  | data type | details                          |
|--------------|-----------|----------------------------------|
| id           | integer   | not null, primary key            |
| name         | string (50) | not null                         |
| author_id    | integer   | not null                         |
| description  | string(100) |                                  |
| public       | boolean   | not null                         |
| created_at   | datetime  | not null                         |
| updated_at   | datetime  | not null                         |

**Associations:**
- A `Setlist` belongs to an `Author` (User) based on `author_id`.
- A `Setlist` has many `Setlist_Items` based on `id`.
- A `Setlist` has many `User_Likes` based on `id`.

## `Setlist_Items`

| column name  | data type | details                          |
|--------------|-----------|----------------------------------|
| id           | integer   | not null, primary key            |
| songsheet_id | integer   | not null, foreign key            |
| setlist_id   | integer   | not null, foreign key            |
| created_at   | datetime  | not null                         |
| updated_at   | datetime  | not null                         |

**Associations:**
- A `Setlist_Item` belongs to a `Songsheet` based on `songsheet_id`.
- A `Setlist_Item` belongs to a `Setlist` based on `setlist_id`.

## `User_Likes`

| column name  | data type | details                          |
|--------------|-----------|----------------------------------|
| id           | integer   | not null, primary key            |
| setlist_id   | integer   | not null, foreign key            |
| demo_id      | integer   | not null, foreign key            |
| user_id      |

 integer   | not null, foreign key            |
| created_at   | datetime  | not null                         |
| updated_at   | datetime  | not null                         |

**Associations:**
- A `User_Like` belongs to a `Setlist` based on `setlist_id`.
- A `User_Like` belongs to a `Demo` based on `demo_id`.
- A `User_Like` belongs to a `User` based on `user_id`.

## `Artists`

| column name  | data type | details                          |
|--------------|-----------|----------------------------------|
| id           | integer   | not null, primary key            |
| name         | string (50) | not null                         |
| created_at   | datetime  | not null                         |
| updated_at   | datetime  | not null                         |

## `Albums`

| column name     | data type | details                          |
|-----------------|-----------|----------------------------------|
| id              | integer   | not null, primary key            |
| artist_id       | integer   | not null, foreign key            |
| year_released   | integer   | not null                         |
| created_at      | datetime  | not null                         |
| updated_at      | datetime  | not null                         |

**Associations:**
- An `Album` belongs to an `Artist` based on `artist_id`.
- An `Album` has many `Songsheets` based on `id`.

## `Ratings`

| column name   | data type | details                          |
|---------------|-----------|----------------------------------|
| id            | integer   | not null, primary key            |
| author_id     | integer   | not null, foreign key            |
| songsheet_id  | integer   | not null, foreign key            |
| rating        | float     | not null                         |
| comment       | varchar(255) | not null                        |
| created_at    | datetime  | not null                         |
| updated_at    | datetime  | not null                         |

**Associations:**
- A `Rating` belongs to an `Author` (User) based on `author_id`.
- A `Rating` belongs to a `Songsheet` based on `songsheet_id`.

## `Demos`

| column name  | data type | details                          |
|--------------|-----------|----------------------------------|
| id           | integer   | not null, primary key            |
| author_id    | integer   | not null, foreign key            |
| audio_file   | mp3       | not null                         |
| public       | boolean   | not null                         |
| created_at   | datetime  | not null                         |
| updated_at   | datetime  | not null                         |

**Associations:**
- A `Demo` belongs to an `Author` (User) based on `author_id`.
- A `Demo` has many `User_Likes` based on `id`.

## `Follows`

| column name         | data type | details                          |
|---------------------|-----------|----------------------------------|
| id                  | integer   | not null, primary key            |
| following_user_id   | integer   | not null, foreign key            |
| followed_user_id    | integer   | not null, foreign key            |
| created_at          | datetime  | not null                         |
| updated_at          | datetime  | not null                         |

**Associations:**
- A `Follow` belongs to a `Following User` based on `following_user_id`.
- A `Follow` belongs to a `Followed User` based on `followed_user_id`.

