# Database Schema


## `users`

***

|     Column        | Data Type |         Details           |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `primary_dining_location`|string| not null                |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ has many `favorited_restaurants` (through favorites)


## `restaurants`
|     Column        | Data Type |         Details           |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `address`         | string    | not null, indexed         |
| `city`            | string    | not null, indexed         |
| `state`           | string    | not null                  |
| `zip_code`        | string    | not null, indexed         |
| `cuisine`         | string    | not null,                 |
| `capacity`        | string    | not null,                 |
| `phone_number`    | string    | not null,                 |
| `opening_time`    | string    | not null, indexed         |
| `closing_time`    | string    | not null, indexed         |
| `price`           | integer   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `name`
+ index on `address`
+ index on `city`
+ has many `reviews`
+ has many `reservations`
+ has many `cuisines` (through cuisines join)
+ has many `favoriters` (through favorites)


## `reservations`
|     Column        | Data Type |         Details           |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | foreign key, not null, indexed|
| `restaurant_id`   | integer   | foreign key, not null, indexed|
| `start_time`      | datetime  | not null, indexed         |
| `end_time`        | datetime  | not null, indexed         |
| `reservation_size`| integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ belongs to `user`
+ belongs to `restaurant`
+ index on `[:user_id, :start_time], unique: true`

## `favorites`
|     Column        | Data Type |         Details           |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | foreign key, not null, indexed|
| `restaurant_id`   | integer   | foreign key, not null, indexed|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ belongs to `user`
+ belongs to `restaurant`
+ index on `[:restaurant_id, :user_id], unique: true`

## `reviews`
|     Column        | Data Type |         Details           |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | foreign key, not null, indexed|
| `restaurant_id`   | integer   | foreign key, not null, indexed|
| `rating`          | integer   | not null                  |
| `body`            | text      | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ belongs to `user`
+ belongs to `restaurant`
+ index on `[:restaurant_id, :user_id], unique: true`

## `cuisines`
|     Column        | Data Type |         Details           |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ has many `restaurant_cuisines`
+ has many `restaurants` (through restaurant_cuisines)

## `restaurant_cuisines`
|     Column        | Data Type |         Details           |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `cuisine_id`      | integer   | foreign key, not null, indexed|
| `restaurant_id`   | integer   | foreign key, not null, indexed|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ belongs to a `cuisine`
+ belongs to a `restaurant`