# Database Schema | Evernote

## Users
| column  |  type | details |
|---|---|---|
| id  | integer  |  primary key |
| username  | string  | not null, unique, indexed  |
| password_digest | string | not null
| session_token | string | not null, unique, indexed

Has many notebooks
Has many notes

## Notes
| column  |  type | details |
|---|---|---|
| id  | integer  |  primary key |
| title | string  | not null, unique, indexed  |
| body | string | not null
| author_id | integer | not null, indexed, foreign key
| notebook_id | integer | indexed, foreign_key

Belongs to user
Belongs to notebook
Has many tags

## Notebooks
| column  |  type | details |
|---|---|---|
| id  | integer  |  primary key |
| author_id | integer | not null, unique, indexed  |

Belongs to user
Notebook has many notes

## Tags
| column  |  type | details |
|---|---|---|
| id  | integer  |  primary key |
| username  | string  | not null, unique, indexed  |

Belongs to note
