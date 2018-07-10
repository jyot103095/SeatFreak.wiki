# Front-end Routes
* `/`
* `/users`
* `/events/:event_id`
* `/venues/:venue_id`
* `/performers/:performer_id`
* `/sell`
* `/checkout`


# Backend Routes
### HTML 
* `GET` `static_pages#root`

## API Endpoints
### session
* `POST` `/api/session`
* `DELETE` `/api/session`

### users
* `POST` `/api/users`
* `PATCH` `/api/users/:user_id`
* `GET` `/api/users/:user_id`

### events
* `GET` `/api/performers/:performer_id/events`
* `GET` `/api/venues/:venue_id/events`

### tickets
* `GET` `/api/events/:event_id/tickets`
* `POST` `/api/tickets`
* `PATCH` `/api/tickets/:ticket_id`

### tracked_items
* `POST` `/api/tracked_items`
* `DELETE` `/api/tracked_items/:tracked_items_id`