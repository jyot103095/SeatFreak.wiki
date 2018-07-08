# Front-end Routes
* `/`
* `/users`
* `/events/:event_id`
* `/venues/:venue_id`
* `/performers/:performer_id`
* `/teams/:team_id`
* `/sell
* `/checkout`


# Backend Routes
## Session 
* `GET` `/api/session`
* `DELETE` `/api/session`

## Users
* `POST` `/api/users`
* `PATCH` `/api/users/:user_id`
* `GET` `/api/users/:user_id`

## Events
* `GET` `/api/events` (filtered by params)

## Tickets
* `GET` `/api/tickets` (filtered by params)
* `POST` `/api/tickets`
* `PATCH` `/api/tickets/:ticket_id`

## Tracker
* `POST` `/api/tracked_events`
* `POST` `/api/tracked_performers`
* `POST` `/api/tracked_teams`
* `DELETE` `/api/tracked_events`
* `DELETE` `/api/tracked_performers`
* `DELETE` `/api/tracked_teams`