# Postgres Database Schema

## `users` 
| column name       | data type | details                              |
|-------------------|-----------|--------------------------------------|
| `id`              | integer   | not null, primary key                |
| `email`           | string    | not null, indexed, unique            |
| `username`        | string    | not null, indexed, unique, limit: 15 |
| `name`            | string    | not null, indexed                    |
| `password_digest` | string    | not null                             |
| `session_token`   | string    | not null, indexed, unique            |
| `bio`             | text      |                                      |
| `birthday`        | date      | not null                             |
| `created_at`      | datetime  | not null                             |
| `updated_at`      | datetime  | not null                             |

+ index on `email, unique: true`
+ index on `username, unique: true`
+ index on `name`
+ index on `session_token, unique: true`

## `article` 
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | text      | not null, limit: 280           |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ index on `author_id`
+ `author_id` references `users`

## `comments`
| column name        | data type | details                           |
|:-------------------|:---------:|:----------------------------------|
| `id`               | integer   | not null, primary key             |
| `body`             | text      | not null, limit: 280              |
| `author_id`        | integer   | not null, indexed, foreign key    |
| `parent_article_id`| integer   | indexed, foreign key              |
| `created_at`       | datetime  | not null                          |
| `updated_at`       | datetime  | not null                          |

+ index on `author_id`
+ index on `parent_article_id`
+ `author_id` references `users`
+ `parent_article_id` references `articles` 

## `follows`

| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `follower_id`     | integer   | not null, indexed, foreign key    |
| `followee_id`     | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `[:follower_id, :followee_id], unique: true`
+ index on `followee_id`
+ `follower_id` references `users`
+ `followee_id` references `users`

## `likes`

| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `liker_id`        | integer   | not null, indexed, foreign key    |
| `likeable_id`     | integer   | not null, indexed, foreign key    |
| `likeable_type`   | string    | not null, indexed                 |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `[:likeable_type, :likeable_id, :liker_id], unique: true`
+ index on `liker_id`
+ `liker_id` references `users`
+ `likeable_id` references `comments` or `articles`
+ `likeable_type` values will be "Post" or "Reply"