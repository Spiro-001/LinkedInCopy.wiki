## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

`users` connect to other `users` via `connections`

## `groups`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, foreign_key, indexed |

`users` connect to groups via `connections`

## `posts`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, foreign_key, indexed |
| group_id    | integer   | not null, foreign_key, indexed |
| body        | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## `comments`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, foreign_key, indexed |
| group_id    | integer   | not null, foreign_key, indexed |
| post_id     | integer   | not null, foreign_key, indexed |
| body        | text      | not null                       |

## `replies`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, foreign_key, indexed |
| group_id    | integer   | not null, foreign_key, indexed |
| comment_id  | integer   | not null, foreign_key, indexed |
| body        | text      | not null                       |

## `likes`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, foreign_key, indexed |
| group_id    | integer   | not null, foreign_key, indexed |
| post_id     | integer   | not null, foreign_key, indexed |
| comment_id  | integer   | not null, foreign_key, indexed |
| reply_id    | integer   | not null, foreign_key, indexed |
| emoji       | text      | not null                       |

## `connections`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign_key, indexed |
| connection_id | integer   | not null, foreign_key, indexed |

# Version 1.1 | Active Records Relationship
![v1.1](https://github.com/Spiro-001/LinkedInCopy/blob/main/wiki/Version_1.1/ConnectIn%20Active%20Records%2001.png)
![v1.1](https://github.com/Spiro-001/LinkedInCopy/blob/main/wiki/Version_1.1/ConnectIn%20Active%20Records%2002.png)
![v1.1](https://github.com/Spiro-001/LinkedInCopy/blob/main/wiki/Version_1.1/ConnectIn%20Active%20Records%2003.png)

# Version 1.0 | Active Records Relationship
![ConnectIn Active Records Relationship Model](https://github.com/Spiro-001/LinkedInCopy/blob/main/wiki/Version_1.0/ConnectIn%20Active%20Records%2001.png)
![ConnectIn Active Records User -> Post | User -> Group -> Post](https://github.com/Spiro-001/LinkedInCopy/blob/main/wiki/Version_1.0/ConnectIn%20Active%20Records%2002.png)
![ConnectIn Active Records](https://github.com/Spiro-001/LinkedInCopy/blob/main/wiki/Version_1.0/ConnectIn%20Active%20Records%2003.png)