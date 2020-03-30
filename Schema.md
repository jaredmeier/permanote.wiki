# Database Schema | Evernote

## `users`
| column  |  type | details |
|---|---|---|
| id | integer | not null, primary key |
| username | string | not null, unique, indexed  |
| password_digest | string | not null |
| session_token | string | not null, unique, indexed |
| created_at | datetime | |
| updated_at | datetime | |

* index on `username`, `unique: true`
* index `session_token`, `unique: true`

* Has many `notes` through `notebooks`
* Has many `tags` through `notes`


## `notes`
| column  |  type | details |
|---|---|---|
| id | integer | not null, primary key |
| title | string | not null, unique, indexed  |
| body | string | not null | |
| notebook_id | integer | not null, indexed, foreign key |
| created_at | datetime | |
| updated_at | datetime | |

* index on title, unique: true
* index on notebook_id
* index on [title, notebook_id], unique: true
* `notebook_id` references `notebooks`

## `notebooks`
| column  |  type | details |
|---|---|---|
| id | integer | not null, primary key |
| name | string | not null, unique, indexed |
| author_id | integer | not null, indexed, foreign key  |
| created_at | datetime | |
| updated_at | datetime | |

* `author_id` references `users`

## `tags`
| column  |  type | details |
|---|---|---|
| id | integer | not null, primary key |
| name | string | not null, unique, indexed |
| note_id | integer | not null, indexed, foreign key |
| created_at | datetime | |
| updated_at | datetime | |

* `note_id` references `notes`
