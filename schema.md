# Database Schema

## users
| column name | data type | details |
| ----------- | --------- | ------- |
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed|
|`email`|string|not null, indexed, unique|
|`img_url`|string|not null|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

## photos
| column name | data type | details |
| ----------- | --------- | ------- |
|`id`|integer|not null, indexed|
|`img_url`|string|not null, indexed|
|`user_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id` references `users`

## follows
| column name | data type | details |
| ----------- | --------- | ------- |
|`id`|integer|not null, indexed|
|`follower_id`|integer|not null, indexed, foreign key|
|`followee_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `follower_id` references `users`
* `followee_id` references `users`

## likes
| column name | data type | details |
| ----------- | --------- | ------- |
|`id`|integer|not null, indexed|
|`user_id`|integer|not null, indexed, foreign key|
|`photo_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `user_id` references `users`
* `photo_id` references `photos`

## comments
| column name | data type | details |
| ----------- | --------- | ------- |
|`id`|integer|not null, indexed|
|`author_id`|integer|not null, indexed, foreign key|
|`photo_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|
* `author_id` references `users`
* `photo_id` references `photos`