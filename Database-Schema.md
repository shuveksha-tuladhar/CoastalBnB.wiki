# Database schema

### `users`

| column name       | data type| details                   |
|-------------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `username`        | string   | not null, unique, indexed |
| `email`           | string   | not null, unique, indexed |
| `password_hash`   | string   | not null                  |
| `phone_number`    | string   | not null                  |
| `avatar_url`      | string   | null                      |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

### `properties`

| column name     | data type| details                   |
|-----------------|----------|---------------------------|
| `id`            | integer  | not null, primary key     |
| `user_id`       | integer  | not null, foreign key     |
| `address`       | string   | not null                  |
| `city`          | string   | not null                  |
| `state`         | string   | null                      |
| `country`       | string   | not null                  |
| `zipcode`       | string   | null                      |
| `name`          | string   | not null                  |
| `description`   | string   | null                      |
| `price`         | string   | not null                  |
| `bedrooms`      | integer  | not null                  |
| `baths`         | integer  | not null                  |
| `max_guest`     | integer  | not null                  |
| `created_at`    | datetime | not null                  |
| `updated_at`    | datetime | not null                  |

### `bookings`

| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `user_id`     | integer  | not null, foreign key |
| `property_id` | integer  | not null, foreign key |
| `start_date`  | datetime | not null              |
| `end_date`    | datetime | not null              |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |

### `property_images`

| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `property_id` | integer  | not null, foreign key |
| `url`         | string   | not null              |

### `amenities`

| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `property_id` | integer  | not null, foreign key |
| `description` | string   | not null              |

### `reviews`

| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `user_id`     | integer  | not null, foreign key |
| `property_id` | integer  | not null, foreign key |
| `review`      | text     |                       |
| `rating`      | integer  | not null              |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |