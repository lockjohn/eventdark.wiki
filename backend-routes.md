
## HTML
---
* `GET / StaticPagesController#root`

## API Endpoints
---
### `users`
* `GET /api/users` - returns organizers
* `GET /api/users/:id` - user show page json.jbuilder with registrations, followings
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `events`
* `GET /api/events` - returns relevant events (filtered by data/params)
* `GET /api/events/:id` - returns event
* `POST /api/events` - creates a event
* `PATCH /api/events/:id` - edit a event * need
* `DELETE /api/events/:id` - remove a event

###`categories`
* `GET /api/categories` - returns list of all categories (filtered by data/params)

### `taggings`
* `POST /api/events/:event_id/taggings` - tag an event
* `DELETE /api/events/:event_id/taggings` - untag an event
Note: taggings does not include a GET route because we will have these routes render the api/events/show.json.jbuilder view.

### `registrations`
* `POST /api/users/:user_id/registrations` - follow an organizer
* `DELETE /api/users/:user_id/registrations` - unfollow an organizer
Note: registrations does not include a GET route because we will have these routes render the api/users/show.json.jbuilder view.
Note: may need to add to organizer's event page...

### `bookmarks`
* `POST /api/users/:user_id/bookmarks` - bookmark an event
* `DELETE /api/users/:user_id/bookmarks` - bookmark an event
Note: bookmarks does not include a GET route because we will have these routes render the api/users/show.json.jbuilder view.

### `followings`
* `POST /api/users/:user_id/followings` - follow an organizer
* `DELETE /api/users/:user_id/followings` - unfollow an organizer
Note: follows does not include a GET route because we will have these routes render the api/users/show.json.jbuilder view.
