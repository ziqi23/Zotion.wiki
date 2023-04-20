`users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |


`journals`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | bigint    | not null, primary key          |
| `journal_icon` | string    | not null                       |
| `journal_name` | string    | not null                       |
| `user_id`      | bigint    | not null, foreign key, indexed |
| `favorite`     | boolean   | not null                       |
| `created_at`   | string    | not null                       |
| `updated_at`   | string    | not null                       |


`pages`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | bigint    | not null, primary key |
| `journal_id`   | bigint    | not null              |
| `html_content` | string    | not null              |
| `css_content`  | string    | not null              |


`journal pages`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | bigint    | not null, primary key |
| `journal_id`   | bigint    | not null              |
| `page_id`      | string    | not null              |


`user journals`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | bigint    | not null, primary key |
| `user_id`     | bigint    | not null              |
| `journal_id`  | bigint    | not null              |
| `favorite`    | boolean   | not null              |


`teams`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | bigint    | not null, primary key |
| `team_name`   | string    | not null              |
| `user_id`     | bigint    | not null              |


`team journals`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | bigint    | not null, primary key |
| `journal_id`  | bigint    | not null              |
| `team_id`     | bigint    | not null              |
