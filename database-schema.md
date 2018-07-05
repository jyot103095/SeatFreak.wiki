## Users
| column_name | data_type | validations |
|:-------------:|:-----------:|:--------------:|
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
|:-------------:|:-----------:|:--------------:|
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `image_url` | string | presence |
| `genre` | string | presence, inclusion |
| `description` | text | |
___________________________________________________

## Teams
| column_name | data_type | validations |
|:-------------:|:-----------:|:--------------:|
| `id` | integer | not null, primary key |
| `name` | string | presence |
| `sport` | string | presence, inclusion|
| `description` | text | |
___________________________________________________

## Venues
| column_name | data_type | validations |
|:-------------:|:-----------:|:--------------:|
| `id` | integer | not null, primary key |
| `name` | string | presence |
| `city` | string | presence, inclusion|
| `address` | string | presence |
| `description` | test | |
___________________________________________________

## Events
| column_name | data_type | validations |
|:-------------:|:-----------:|:--------------:|
| `id` | integer | not null, primary key |
| `venue_id` | integer | presence, foreign key |
| `performer_id` | integer | |
| `team_id` | integer | |
| `date` | time | presence |
| `time` | time | presence |
* `venue_id` refers to `venues`
* `performer_id` refers to `performers`
* `team_id` refers to `teams`
* index on `venue_id`
* index on `performer_id`
* index on `team_id`
______________________________________________

## Tickets
| column_name | data_type | validations |
|:-------------:|:-----------:|:--------------:|
| `id` | integer | not null, primary key |
| `user_id` | integer | presence, foreign key |
| `event_id` | integer | presence, foreign key |
| `seat_id` | integer | presence, foreign key |
| `price` | integer | presence |
| `deal_score` | integer | presence |
* `user_id` refers to `users`
* `event_id` refers to `events`
* 
* [ `event_id`, `seat_id` ] must be unique
