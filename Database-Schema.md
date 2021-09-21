# `User`

| **column name**   | **data type** | **details**                 |   |   |
|-------------------|---------------|-----------------------------|---|---|
| `id`              | integer       | null false, indexed, unique |   |   |
| `username`        | string        | null false, indexed, unique |   |   |
| `email`           | string        | null false, indexed, unique |   |   |
| `password_digest` | string        | null false                  |   |   |
| `session_token`   | string        | null false, indexed, unique |   |   |
| `first_name`      | string        | null false                  |   |   |
| `last_name`       | string        | null false                  |   |   |
| `date_of_birth`   | date          | null false                  |   |   |
| `created_at`      | datetime      | null false                  |   |   |
| `update_at`       | datetime      | null false                  |   |   |


+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ has_many `listings, bookings and reviews`

# `Listing`

| **column name** | **data type** | **details**                            |   |   |
|-----------------|---------------|----------------------------------------|---|---|
| `id`            | integer       | not null, indexed, unique, primary key |   |   |
| `title`         | string        | not null                               |   |   |
| `price`         | float         | not null                               |   |   |
| `owner_id`      | integer       | not null, indexed, foreign key         |   |   |
| `description`   | text          | not null                               |   |   |
| `bathroom`      | float         | not null                               |   |   |
| `bedroom`       | float         | not null                               |   |   |
| `updated_at`    | datetime      | not null                               |   |   |
| `created_at`    | datetime      | not null                               |   |   |
| `guest_id`      | integer       | not null, indexed, foreign key         |   |   |

+ belongs_to host (user)
+ index on `owner_id`
+ `owner_id` references `user`
+ has_many guest

# `Reservation`

| **column name**   | **data type** | **details**                            |   |   |
|-------------------|---------------|----------------------------------------|---|---|
| `id`              | integer       | not null, indexed, unique, primary key |   |   |
| `check_in_date`   | datetime      | not null                               |   |   |
| `check_out_date`  | datetime      | not null                               |   |   |
| `guest_id`        | integer       | not null, indexed, foreign key         |   |   |
| `number_of_guest` | float         | not null                               |   |   |
| `listing_id`      | integer       | not null, indexed, foreign key         |   |   |
| `updated_at`      | datetime      | not null                               |   |   |
| `created_at`      | datetime      | not null                               |   |   |

+ `guest_id` references `users`
+ index on `guest_id` 
+ index on `listing_id`
+ `listing_id` references `listing`


# `Review`

| **column name** | **data type** | **details**                            |   |   |
|-----------------|---------------|----------------------------------------|---|---|
| `id`            | integer       | not null, indexed, unique, primary key |   |   |
| `user_id`       | integer       | not null, indexed, foreign key         |   |   |
| `rating`        | integer       | not null                               |   |   |
| `body`          | text          | not null                               |   |   |
| `listing_id`    | integer       | not null, indexed, foreign key         |   |   |
| `updated_at`    | datetime      | not null                               |   |   |
| `created_at`    | datetime      | not null                               |   |   |

+ `user_id` references `user`
+ `listing_id` references `listing`
+ index on `user_id`
+ index on `listing_id`
