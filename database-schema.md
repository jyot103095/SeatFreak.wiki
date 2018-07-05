## Users
| column_name | data_type | validations |
|:-------------|:----------|:----------|
| `id` | integer | not null, primary key |
| `email` | string | not null, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `image_url` | string | |
* index on `email, unique: true`
* index on `session_token, unique: true`
___________________________________________________

## Performers
| column_name | data_type | validations |
|:-------------|:----------|:----------|
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `image_url` | string | not null |
| `genre` | string | not null, inclusion |
| `description` | text | |
___________________________________________________

## Teams
| column_name | data_type | validations |
|:-------------|:----------|:----------|
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `sport` | string | not null, inclusion|
| `description` | text | |
___________________________________________________

## Venues
| column_name | data_type | validations |
|:-------------|:----------|:----------|
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `city` | string | not null, inclusion|
| `address` | string | not null |
| `image_url` | string | not null |
| `description` | text | |
___________________________________________________

## Events
| column_name | data_type | validations |
|:-------------|:----------|:----------|
| `id` | integer | not null, primary key |
| `venue_id` | integer | not null, foreign key |
| `performer_id` | integer | |
| `team_id` | integer | |
| `date` | time | not null |
| `time` | time | not null |
* `venue_id` refers to `venues`
* index on `venue_id`
______________________________________________

## EventPerformers
| column_name | data_type | validations |
|:-------------|:----------|:----------|
| `id` | integer | not null, primary key |
| `performer_id` | integer | not null, foreign key |
| `event_id` | integer | not null, foreign key |
* `performer_id` refers to `performers`/`teams`
* `event_id` refers to `events`
* index on `performer_id`
* index on `event_id`
_______________________________________________

## Tickets
| column_name | data_type | validations |
|:-------------|:----------|:----------|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key |
| `event_id` | integer | not null, foreign key |
| `section` | integer | not null |
| `row` | integer | not null |
| `seat` | integer | not null |
| `price` | integer | not null |
| `deal_score` | integer | not null |
* `user_id` refers to `users`
* `event_id` refers to `events`
* index on `user_id`
* index on `event_id`
______________________________________________

## Tracked Events
| column_name | data_type | validations |
|:-------------|:----------|:----------|
| `id` | integer | not null, primary key |
| `event_id` | integer | not null, foreign key |
| `user_id` | integer | not null, foreign key |
* `event_id` refers to `events`
* `user_id` refers to `users`
* index on `[ user_id, event_id ], unique: true`
______________________________________________

## Tracked Performers
| column_name | data_type | validations |
|:-------------|:----------|:----------|
| `id` | integer | not null, primary key |
| `performer_id` | integer | not null, foreign key |
| `user_id` | integer | not null, foreign key |
* `performer_id` refers to `performers`
* `user_id` refers to `users`
* index on `[ user_id, performer_id ], unique: true`
______________________________________________

## Tracked Teams
| column_name | data_type | validations |
|:-------------|:----------|:----------|
| `id` | integer | not null, primary key |
| `team_id` | integer | not null, foreign key |
| `user_id` | integer | not null, foreign key |
* `team_id` refers to `teams`
* `user_id` refers to `users`
* index on `[ user_id, team_id ], unique: true`