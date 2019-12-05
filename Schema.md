## `users`

|Column Name|Date Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index `:username, unique: true`
* index `:email, unique: true`
* index `:session_token, unique: true`

## `videos`

|Column Name|Date Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`title`|string|not null, indexed|
|`description`|text|not null|
|`view_count`|integer|not null|
|`url(TBD?)`|string|not null|
|`uploader_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `:uploader_id` references `users`
* index `:title`
* index `:uploader_id`

## `likes`

|Column Name|Date Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`video_id`|integer|not null, indexed, foreign key|
|`like_type`|string|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `:user_id` references `users`
* `:video_id` references `videos`
* index `[:user_id, :video_id], unique: true`

## `comments`

|Column Name|Date Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`user_id`|integer|not null, indexed, foreign key|
|`video_id`|integer|not null, indexed, foreign key|
|`parent_comment_id`|integer|not null, indexed, foreign key|
|`reply_ids`|integer[]|not null|
|`body`|text|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `:user_id` references `users`
* `:video_id` references `videos`
* `:parent_comment_id` references `comments`
* index `:user_id`
* index `:video_id`
* index `:parent_comment_id`