Welcome to the mumblr wiki!

**Users**
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| username        | string(15)| not null, unique      |
| email           | string    | not null, unique      |
| age             | integer.  | not null              |
| hashed password | string    | not null              |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

**Posts**
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary_key |
| post_id     | integer   | foreign_key           |
| body        | text      |                       |
| content_url | text      |                       |
| tags        | string    |                       |
| user_id     | integer   |  foreign key          |
| created_at  | date_time | not null              |
| updated_at  | date_time | not null              |
* user_id references users

**Likes (join table)**
| Column Name| Data Type | Details               |
|------------|-----------|-----------------------|
| id         | integer   | not null, primary_key |
| user_id    | integer   | not null, foreign_key |
| post_id    | integer   | not null, foreign_key |
| created_at | date_time | not null              |
| updated_at | date_time | not null              |
* user_id references users
* post_id references posts

**Follows (join table)** 
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary_key |
| user_id      | integer   | not null, foreign_key |
| followed_id  | integer   | not null, foreign_key |
| created_at   | date_time | not null              |
| updated_at   | date_time | not null              |
* user_id references users
* followers_id references users

**Replies**
| Column Name| Data Type | Details               |
|------------|-----------|-----------------------|
| id         | integer   | not null, primary_key |
| user_id    | integer   | not null, foreign_key |
| post_id    | integer   | not null, foreign_key |
| body       | text      | not null              |
| created_at | date_time | not null              |
| updated_at | date_time | not null              |
* user_id references users 
* post_id references posts 

**tags**
id
post id
string

**Reblog bonus**
id 
post id
user id