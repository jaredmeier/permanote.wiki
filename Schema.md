# Database Schema | Evernote

## Users
| column  |  type | details |
|---|---|---|
| id  | integer  |  primary key |
| username  | string  | not null, unique, indexed  |
| password_digest | string | not null
|session_token | string | not null, unique, indexed

Has many notebooks
Has many notes

## Notes
Belongs to user
Belongs to notebook
Has many tags

## Notebooks
User has many notebooks
Notebook has many notes

## Tags
Belongs to note
