## Users

| column_name | data_type | validations |
|-------------|-----------|--------------|
| `id` | integer | |
| `email` | string | presence, unique |
| `password_digest` | string | presence |
| `session_token` | string | presence, unique |
* Add index to `session_token`
___________________________________________________
## Artists
| column_name | data_type | validations |
|-------------|-----------|--------------|
| `id` | integer | |
| `name` | string | presence |
| 
___________________________________________________
## Events
| column_name | data_type | validations |
|-------------|-----------|--------------|
| `id` | integer | |
| `venue_id` | integer | presence, foreign key |
| `artist_id` | integer | |
| `team_id` | integer | |
| `date` | time | presence |
| `time` | time | presence |
______________________________________________

## Tickets

| column_name | data_type | validations |
|-------------|-----------|--------------|
| `id` | integer | |
| `user_id` | integer | presence, foreign key |
| `event_id` | integer | presence, foreign key |
| `seat_id` | integer | presence, foreign key |
| `deal_score` | integer | presence |
* Add index to `user_id`, `event_id`, `seat_id`, `deal_score`
* [ `event_id`, `seat_id` ] must be unique
