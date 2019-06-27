## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | optional                  |
| `birthday`        | date      | not null                  |
| `bio`             | text      | optional                  |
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
* `has_many :hashtags`
* `has_many :tags`

## `post_likes`

|column name|data type| details|
|-|-|-|
|`id`| integer| not null, primary key|
|`user_id`|integer| not null, indexed, foreign key|
|`post_id`|integer| not null, indexed, foreign key|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

*`user_id` references user's `id`
* `photo_id` references photo's `id`
* Index on `[:user_id, :likable_id]` for faster recall
* Joins table for likes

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

## `comment_likes`

|column name|data type| details|
|-|-|-|
|`id`| integer| not null, primary key|
|`user_id`|integer| not null, indexed, foreign key|
|`comment_id`|integer | not null, indexed, foreign key|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

*`user_id` references user's `id`
* `photo_id` references photo's `id`
* Index on `[:user_id, :likable_id]` for faster recall
* Joins table for likes

## `follows`

|column name|data type| details|
|-|-|-|
|`id`| integer| not null, primary key|
|`followed_id`| integer| not null, indexed, foreign key|
|`follower_id`|integer| not null, indexed, foreign key|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* Joins table for follows

## Bonus features

## `tags`

|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`tagged_id`|integer| not null, foreign key|
|`tagger_id`|integer| not null, foreign key|

* `tags` are universal and don't have any "scope" users are notified and link-able on posts and comments through tags

## `post_hashtag`

|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`hashtag_id`|integer| not null, indexed, foreign key|
|`post_id`| integer | not null, indexed, foreign key|

## `comment_hashtag`

|column name|data type| details|
|-|-|-|
|`id`|integer|not null, primary key|
|`hashtag_id`|integer| not null, indexed, foreign key|

* `post_id` analog is not required as Instagram does not seem to display posts with hashtags in their comments to their respective hashtag page


