# Schema

# Postgres Database Schema

## **users**
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|:------|
| id |  integer | not null, primary_key |
| username |  string  | not null, indexed, unique |
| email | string | not null, indexed, unique |
| description | text | not null |
| genre | string | not null |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |


* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* user has many albums
* user has many songs through albums

## **albums**
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|:------|
| id |  integer | not null, primary_key |
| title |  string  | not null, indexed, unique |
| description | text | optional |
| author_id | integer | not null, indexed, foreign key |
| genre | string | not null | created_at | datetime | not null |
| updated_at | datetime | not null |

* author_id references user
* index on author_id
* album belongs to a user

## **songs**
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|:------|
| id |  integer | not null, primary_key |
| title |  string  | not null, indexed, unique |
| description | text | optional |
| album_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |


* album_id references album
* index on album_id
* a song belongs to an album

