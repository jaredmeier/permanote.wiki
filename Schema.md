# Database Schema | Permanote

## `users`
| column  |  type | details |
|---|---|---|
| id | integer | not null, primary key |
| email | string | not null, unique, indexed  |
| full_name | string |  |
| password_digest | string | not null |
| session_token | string | not null, unique, indexed |
| created_at | datetime | |
| updated_at | datetime | |

* index on `email, unique: true`
* index on `session_token, unique: true`
* Has many `notes` through `notebooks`

## `notebooks`
| column  |  type | details |
|---|---|---|
| id | integer | not null, primary key |
| name | string | not null, unique, indexed |
| author_id | integer | not null, indexed, foreign key |
| created_at | datetime | |
| updated_at | datetime | |

* index on `[name, author_id], unique: true`
* index on `author_id`
* `author_id` references `users`


## `notes`
| column  |  type | details |
|---|---|---|
| id | integer | not null, primary key |
| title | string | not null, indexed  |
| body | text | not null | |
| notebook_id | integer | not null, indexed, foreign key |
| created_at | datetime | |
| updated_at | datetime | |

* index on `title` [not unique because Evernote lets you create multiple notes with same title]
* index on `notebook_id`
* `notebook_id` references `notebooks`

## `tags`
| column  |  type | details |
|---|---|---|
| id | integer | not null, primary key |
| name | string | not null, indexed |
| author_id | integer | not null, indexed, foreign key |
| created_at | datetime | |
| updated_at | datetime | |

* index on `[name, author_id], unique: true`
* `author_id` references `users`

## `note_tags`
| column  |  type | details |
|---|---|---|
| id | integer | not null, primary key |
| note_id | integer | not null, indexed, foreign key |
| tag_id | integer | not null, indexed, foreign key |
| created_at | datetime | |
| updated_at | datetime | |

* index on `[note_id, tag_id], unique: true`
* `note_id` references `notes`
* `tag_id` references `tags`
