![](https://i.imgur.com/v6GpyWF.png)

# **Database Schema**

## `Users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| firstName   | string (20)   | not null              |
| lastName   | string (20)   | not null               |
| username   | string (20)   | not null, unique, indexed |
| email       | string (50)   | not null, unique |
| hashed_password   | string (20)   | not null               |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |



## `Songsheets`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string (50)   | not null          |
| body       | string(1000)   | not null         |
| author_id     | integer   | not null, foreign key              |
| artist_id     | integer   | not null, foreign key              |
| album_id      | integer   | not null, foreign key |
| song_name       | string (50)   | not null          |
| key       | string (20)   | not null          |
| version    | integer     | not null
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## `Setlists`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key, foreign key |
| name       | string (50)   | not null              |
| author_id        | integer | not null            |
| description   | string(100)    |
| public   | boolean    |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

<!-- * `stockHistoryId` references `StockHistory` table -->

## `Setlist_Items`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| songsheet_id        | integer   | not null foreign key |
| setlist_id        | integer   | not null foreign key |
| created_at   | datetime   | not null         |
| updated_at | datetime   | not null           |

## `User_Likes`

| column name   | data type | details                   |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key     |
| setlist_id        | integer   | not null foreign key |
| demo_id        | integer   | not null foreign key |
| user_id        | integer   | not null foreign key |
| created_at   | datetime   | not null         |
| updated_at | datetime   | not null           |

<!-- * `watchListId` references `WatchList` table
* `stockId` references `Stock` table -->

## `Artists`

| column name   | data type | details                   |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key     |
| name          | string (50) | not null
| created_at   | datetime   | not null         |
| updated_at | datetime   | not null           |

<!-- * `userId` references `Users` table -->

## `Albums`

| column name   | data type | details                   |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key     |
| artist_id        | integer   | not null foreign key |
| year_released          | integer | not null
| created_at   | datetime   | not null         |
| updated_at | datetime   | not null           |

## `Ratings`

| column name   | data type | details                   |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key     |
| author_id        | integer   | not null foreign key |
| songsheet_id        | integer   | not null foreign key |
| rating          | float | not null
| comment          | varchar(255) | not null
| created_at   | datetime   | not null         |
| updated_at | datetime   | not null           |

## `Demos`

| column name   | data type | details                   |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key     |
| author_id        | integer   | not null foreign key |
| audio_file        | mp3   | not null |
| public          | boolean | not null
| created_at   | datetime   | not null         |
| updated_at | datetime   | not null           |

## `Follows`

| column name   | data type | details                   |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key     |
| following_user_id        | integer   | not null foreign key |
| followed_user_id        | integer   | not null foreign key |
| created_at   | datetime   | not null         |
| updated_at | datetime   | not null           |


