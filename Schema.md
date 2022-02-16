# Postgres Database Schema

## `users` 
| column name       | data type | details                              |
|-------------------|-----------|--------------------------------------|
| `id`              | integer   | not null, primary key                |
| `email`           | string    | not null, indexed, unique            |
| `handle`          | string    | not null, indexed, unique, limit: 15 |
| `name`            | string    | not null, indexed                    |
| `password_digest` | string    | not null                             |
| `session_token`   | string    | not null, indexed, unique            |
| `bio`             | text      |                                      |
| `birthday`        | date      | not null                             |
| `created_at`      | datetime  | not null                             |
| `updated_at`      | datetime  | not null                             |

+ index on `email, unique: true`
+ index on `handle, unique: true`
+ index on `name`
+ index on `session_token, unique: true`

// Index on foreign keys and columns that you will frequently search by

## `chirps` 
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | text      | not null, limit: 280           |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ index on `author_id`
+ `author_id` references `users`

## `replies`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `body`            | text      | not null, limit: 280              |
| `author_id`       | integer   | not null, indexed, foreign key    |
| `parent_chirp_id`  | integer   | indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `author_id`
+ index on `parent_post_id`
+ `author_id` references `users`
+ `parent_post_id` references `posts` 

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

// We don't need a separate index for `follower_id` because indexing on multiple columns together also gives us the benefit of having indexed on the first column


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
+ `likeable_id` references `replies` or `posts`
+ `likeable_type` values will be "Post" or "Reply"
// This is a polymorphic association, as both `posts` and `replies` can be liked! The likeable_type will be "Post" or "Reply" and the likeable_id will be that particular entry's id.

# Bonuses
## `hashtags`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `tag`             | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `tag, unique: true`

## `post_tags`

| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `post_id`         | integer   | not null, indexed, foreign key    |
| `tag_id`          | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `[:post_id, :tag_id], unique: true`
+ index on `tag_id`
+ `tag_id` references `hashtags`
+ `post_id` references `posts`

// As part of creating a new post or updating an old one, we'll parse through the string for any hashtags and create associations with them, creating new entries in hashtags for those that don't yet exist

## `reposts`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `reposter_id`     | integer   | not null, indexed, foreign key    |
| `post_id`         | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `[:post_id, :remixer_id], unique: true`
+ index on `remixer_id`
+ `reposter_id` references `users`
+ `post_id` references `posts`