# Root
  * `GET` Controller Action `static_pages#root` Route `/`

# APIs
## `users`
  * `GET` Controller Action `api/users#index` Route `/api/users/:id` gets user information
  * `POST` Controller Action `api/users#create` Route `/api/users` sign up
## `sessions`
  * `POST` Controller Action `api/session#create` Route `/api/session` creates new session/login
  * `DELETE` Controller Action `api/session#destroy` Route `/api/session` logout
## `posts`
  * `GET` Controller Action `api/posts#index` Route `/api/posts` gets all posts (will later only be posts made by user's follows) by most recent
  * `POST` Controller Action `api/posts#create` Route `/api/posts` creates new post
  * `GET` Controller Action `api/posts#edit` Route `/api/post/:post_id/edit` edit a post
  * `PATCH` Controller Action `api/posts#update` Route `/api/post/:post_id` updates edited post in database
  * `GET` Controller Action `api/posts#show` Route `/api/post/:post_id` fetches post
  * `DELETE` Controller Action `api/posts#destroy` Route `/api/post/:post_id` deletes post
## `comments`
 * `GET` Controller Action `api/comments#index` Route `/api/comments` gets all comments (will later only be comments made on shown posts)
  * `POST` Controller Action `api/comments#create` Route `/api/comments` creates new comment
  * `GET` Controller Action `api/comments#edit` Route `/api/comment/:comment_id/edit` edit a comment
  * `PATCH` Controller Action `api/comment#update` Route `/api/comment/:comment_id` updates edited comment in database
  * `DELETE` Controller Action `api/comments#destroy` Route `/api/comment/:comment_id` deletes comment
## `post_likes`
## `comment_likes`