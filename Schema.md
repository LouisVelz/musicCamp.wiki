# Schema

# Postgres Database Schema

## **users**
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|:------|
| id |  integer | not null, primary_key |
| username |  string  | not null, indexed, unique |
| email | string | not null, indexed, unique |
| description | text | not null |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* user has many albums
* user has many songs through albums
* users can follow many genres through polymorphic association
* has_many :genre_joins, as: :genreable
  has_many :genres, through: :genre_joins


## **Genres**
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|:------|
| id | integer | not null, primary key|
| genre_tag |  string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* genre tag will have a pre-defined value from an array of genres that can be followed by users, songs, or albums through the genres-join polymorphic table
* has many genre-joins

## **Genre-joins**
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|:------|
| genre_id | integer | not null|
| genreable_id |  integer | not null |
| genreable_type | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* add_index :genre_joins, [:genreable_id, :genreable_type]
* belongs to genreable, polymorphic = true
* belongs to user
* belongs to album
* belongs to song


## **albums**
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|:------|
| id |  integer | not null, primary_key |
| title |  string  | not null, indexed, unique |
| description | text | optional |
| artist_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* author_id references user
* index on author_id
* album belongs to an artist
* has_many :genre_joins, as: :genreable
  has_many :genres, through: :genre_joins

## **songs**
| Column Name   |      Data Type      |  Details |
|----------|:-------------:|:------|
| id |  integer | not null, primary_key |
| title |  string  | not null, indexed, unique |
| track_num | integer | not null | 
| description | text | optional |
| album_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |


* album_id references album
* index on album_id
* a song belongs to an album
* has_many :genre_joins, as: :genreable
  has_many :genres, through: :genre_joins

## **Bonus (Collection table) **
* consider making a collections table that can house many albums for a user 

