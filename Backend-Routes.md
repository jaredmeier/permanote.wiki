## HTML
* `GET StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - create account

### `session`
* `GET /api/session` - log in
* `DELETE /api/session` - log out

### `notes`
* `GET /api/notes` - returns notes, filtered by data
* `GET /api/notes/:id` - returns note
* `POST /api/notes` - creates note
* `PATCH /api/notes/:id` - edits note
* `DELETE /api/notes` - deletes note


### `notebooks`
* `GET /api/notebooks` - returns notebooks, filtered by data
* `GET /api/notebooks/:id` - returns notebook
* `POST /api/notebooks` - creates notebook
* `PATCH /api/notebooks/:id` - edits notebook
* `DELETE /api/notebooks` - deletes notebook

### `tags`
* `GET /api/tags` - returns tags, filtered by data
* `POST /api/tags` - creates tag
* `PATCH /api/tags/:id` - edits tag
* `DELETE /api/tags` - deletes tag

### `note_tags`
* `GET /api/tags` - returns tags, filtered by data
* `POST /api/tags` - creates tag
* `PATCH /api/tags/:id` - edits tag
* `DELETE /api/tags` - deletes tag



CRUD
Get Post Patch Delete