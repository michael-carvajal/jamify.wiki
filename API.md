# API Documentation

| Request         | Purpose                                            | Return Value                                                         |
| --------------- | -------------------------------------------------- | -------------------------------------------------------------------- |
| GET /api/songsheets  | Retrieve all songsheets                  | ```{'id': INT, 'title': STRING, 'body': STRING, 'artist_id': INT, 'author_id': INT, 'genre_id': INT, 'album_id': INT} ```                                             |
| POST /api/songsheets | Create Songsheet                 | ```{'id': INT, 'title': STRING, 'body': STRING, 'artist_id': INT, 'author_id': INT, 'genre_id': INT, 'album_id': INT} ``` |
| DELETE /api/songsheets/{id} | Delete Songsheet               | ```{'id': INT, 'title': STRING, 'body': STRING, 'artist_id': INT, 'author_id': INT, 'genre_id': INT, 'album_id': INT} ``` |
| PUT /api/songsheets/{id} | Returns updated Songsheet             | ```{'id': INT, 'title': STRING, 'body': STRING, 'artist_id': INT, 'author_id': INT, 'genre_id': INT, 'album_id': INT}``` |
| GET /api/setlists/ | Gets all Setlists             | ```{'id': INT, 'name': STRING, 'description': STRING, 'created_at': DATE, 'updated_at': DATE, 'author_id': INT, 'public': BOOLEAN}``` |
| POST /api/setlists/ | Returns created setlist           | ```{'id': INT, 'name': STRING, 'description': STRING, 'created_at': DATE, 'updated_at': DATE, 'author_id': INT, 'public': BOOLEAN}``` |
| DELETE /api/setlists/{id}| Deletes setlist with id all           | ```{'id': INT, 'name': STRING, 'description': STRING, 'created_at': DATE, 'updated_at': DATE, 'author_id': INT, 'public': BOOLEAN}``` |
| PUT /api/setlists/{id}| Returns updated Setlist          | ```{'id': INT, 'name': STRING, 'description': STRING, 'created_at': DATE, 'updated_at': DATE, 'author_id': INT, 'public': BOOLEAN}``` |
| GET /api/demos/ | Gets all Demos             | ```{'id': INT, 'file_link': STRING, 'name': STRING, 'created_at': DATE, 'public': BOOLEAN, 'author_id': INT}``` |
| POST /api/aws/demo/ | Returns created Demo          | ```{'id': INT, 'file_link': STRING, 'name': STRING, 'created_at': DATE, 'public': BOOLEAN, 'author_id': INT}``` |
| DELETE /api/aws/demo/{id}| Deletes Demo with id            | ```{'id': INT, 'file_link': STRING, 'name': STRING, 'created_at': DATE, 'public': BOOLEAN, 'author_id': INT}``` |
| GET /api/ratings/ | Gets all Ratings             | ```{'id': INT, 'comment': STRING, 'songsheet_id': INT, 'created_at': DATE, 'updated_at': DATE, 'author_id': INT, 'rating': FLOAT}``` |
| POST /api/ratings/ | Returns created Rating          | ```{'id': INT, 'comment': STRING, 'songsheet_id': INT, 'created_at': DATE, 'updated_at': DATE, 'author_id': INT, 'rating': FLOAT}``` |
| DELETE /api/ratings/{id}| Deletes Rating with id          | ```{'id': INT, 'comment': STRING, 'songsheet_id': INT, 'created_at': DATE, 'updated_at': DATE, 'author_id': INT, 'rating': FLOAT}``` |
| PUT /api/ratings/{id}| Returns updated Rating          | ```{'id': INT, 'comment': STRING, 'songsheet_id': INT, 'created_at': DATE, 'updated_at': DATE, 'author_id': INT, 'rating': FLOAT}``` |
