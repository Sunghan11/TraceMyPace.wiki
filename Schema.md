## `users`
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|email      | string  | not null, indexed|
|first_name | string  | not null |
|last_name  | string  | not null |
|gender     | string  | not null |
|location   | string  | not null |
|birth_date | datetime  | not null |
|password_digest| string| not null|
|session_token|string|not null|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* index on `email, unique: true`
* index on `session_token, unique: true`

 ## `routes`
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|name       | string  | not null|
|user_id    | string  | not null, indexed, foreign_key|
|activity   | string  | not null|
|start_location| string | not null|
|end_location| string | not null|
|route_map  | string  | not null|
|distance   | integer | not null|
|created_at|datetime|not null|
|updated_at|datetime| not null|

* add_index to `user_id`
* `user_id` references `users`

 ## `friends`
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|requester_id| string  | not null, indexed, foreign_key|
|requestee_id| string  | not null, indexed, foreign_key|
|status     | string  | not null, default: "pending"|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* add_index to `requester_id`
* add_index to `requested_friend_id`
* `requester_id` references `users`
* `requested_friend_id` references `users`

## `comments`
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|body       | string  | not null | not null |
|author_id  | integer | not null | not null, indexed, foreign_key|
|status_id  | integer | not null | not null, indexed, foreign_key |
|parent_comment_id | integer  | indexed, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* add_index to `author_id`
* add_index to `parent_comment_id`
* `author_id` references `users`
* `status_id` references `comments`
* `parent_comment_id` references `comments`


 ## `status`
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|user_id    | string  | not null, indexed, foreign_key|
|status     | string  |      |
|created_at|datetime|not null|
|updated_at|datetime| not null|

* add_index to `user_id`
* `user_id` references `users`