## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | optional                  |
| `birthday`        | date      | not null                  |
| `email`           | email     | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* Index on `username, unique: true`
* Index on `email, unique: true`
* Index on `session_token, unique: true`
* Including `birthday, presence: true` at model level to enforce age restrictions

## `posts`

|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`caption`|string|optional|
|`author_id`| integer| not null, indexed, foreign key|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* Index on `author_id, unique: true`
* `posts` belong to a `user`
* `author_id` is keyed to a user's `id`

## `comments`

|column name|data type| details|
|-|-|-|
|`id`| integer| not null, primary key|
|`body`|text| not null|
|`user_id`|integer| not null, indexed, foreign key|
|`post_id`|integer| not null, indexed, foreign key|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `user_id` references a user's `id`
* `photo_id` references a photo's `id`
* indexed on `[:photo_id]`
* indexed on `[:post_id]`
* comment `belongs_to` a `user`
* comment `belongs_to` a `post`
* comment `has_many likes`

## `likes`

|column name|data type| details|
|-|-|-|
|`id`| integer| not null, primary key|
|`user_id`|integer| not null, indexed, foreign key|
|`likeable_type`|text | not null|
|`likable_id`|integer | not null, indexed, foreign key|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

*`user_id` references user's `id`
* `photo_id` references photo's `id`
* Index on `[:user_id, :likable_id]` for faster recall
* Joins table for likes

