# Database Schema | Evernote

## `users`
| column  |  type | details |
|---|---|---|
| id  | integer  |  not null, primary key |
| username  | string  | not null, unique, indexed  |
| password_digest | string | not null |
| session_token | string | not null, unique, indexed |
| created_at | datetime | |
| updated_at | datetime | |

* Has many notebooks
* Has many notes through notebooks

## `notes`
| column  |  type | details |
|---|---|---|
| id  | integer  |  not null, primary key |
| title | string  | not null, unique, indexed  |
| body | string | not null | |
| notebook_id | integer | not null, indexed, foreign key |
| created_at | datetime | |
| updated_at | datetime | |

* `notebook_id` references notebooks

## `notebooks`
| column  |  type | details |
|---|---|---|
| id  | integer  |  not null, primary key |
| name  | string  |  not null, unique, indexed |
| author_id | integer | not null, indexed, foreign key  |
| created_at | datetime | |
| updated_at | datetime | |

* `author_id` references users

Belongs to user
Notebook has many notes

## `tags`
| column  |  type | details |
|---|---|---|
| id  | integer  |  not null, primary key |
| name  | string  |  not null, unique, indexed |
| author_id | integer | not null, indexed, foreign key |
| note_id  | integer  | not null, indexed, foreign key |
| created_at | datetime | |
| updated_at | datetime | |

note_id references notes
