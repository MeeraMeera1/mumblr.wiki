Welcome to the mumblr wiki!

Users table: 
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| username        | string(15)| not null, unique      |
| first name      | string(30)| not null              |
| last name       | string(30)| not null              |
| email           | string    | not null, unique      |
| hashed password | string    | not null              |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |