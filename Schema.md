# `users`
| column name       | data type | details                   |
| ----------------- | --------- | ------------------------- |
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `img_url`         | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

# `businesses`
| column name  | data type | details               |
| ------------ | --------- | --------------------- |
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null, indexed     |
| `address`    | string    | not null, indexed     |
| `city`       | string    | not null, indexed     |
| `state`      | string    | not null, indexed     |
| `zipcode`    | integer   | not null, indexed     |
| `phone`      | string    |                       |
| `url`        | string    | not null              |
| `img_url`    | string    | not null              |
| `latitude`   | float     |                       |
| `longitude`  | float     |                       |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

# `reviews`  
| column name  | data type | details               |
| ------------ | --------- | --------------------- |
| `id`         | integer   | not null, primary key |
| `body`       | text      | not null,             |
| `rating`     | integer   | not null,             |
| `author_id`  | integer   | not null, foreign key |
| `business_id`| integer   | not null, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |