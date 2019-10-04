# Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| timestamp       | datetime  | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: tru
# Books
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null, unique      |
| author      | string    | not null              |
| body        | string    | not null              |
| cover_url   | url       |                       |
| timestamp   | datetime  | not null              |
# Bookshelves
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| name        | string    | not null              |
| timestamp   | datetime  | not null              |
# Bookshelf_books
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| book_id     | integer   | not null              |
| bookshelf_id| integer   | not null              |
| timestamp   | datetime  | not null              |
# Reviews
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| book_id     | integer   | not null              |
| body        | text      | not null              |
| rating      | integer   |                       |
| timestamp   | datetime  | not null              |