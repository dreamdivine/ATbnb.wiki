# User/Sign-up/Log-in/Log-out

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


+ index on username, unique: true
+ index on email, unique: true
+ index on session_token, unique: true
+ has_many listings, bookings and reviews

# Listing 

| **column name** | **data type** | **details**                            |   |   |
|-----------------|---------------|----------------------------------------|---|---|
| `id`            | integer       | not null, indexed, unique, primary key |   |   |
| `title`         | string        | not null                               |   |   |
| `price`         | integer       | not null                               |   |   |
| `owner_id`      | integer       | not null, indexed, foreign key         |   |   |
| `description`   | text          | not null                               |   |   |
| `bathroom`      | integer       | not null                               |   |   |
| `bedroom`       | integer       | not null                               |   |   |
| `updated_at`    | datetime      | not null                               |   |   |
| `created_at`    | datetime      | not null                               |   |   |

+ belongs_to host (user)

# Booking/Reservation

| **column name**   | **data type** | **details**                            |   |   |
|-------------------|---------------|----------------------------------------|---|---|
| `id`              | integer       | not null, indexed, unique, primary key |   |   |
| `check_in_date`   | datetime      | not null                               |   |   |
| `check_out_date`  | datetime      | not null                               |   |   |
| `guest_id`        | integer       | not null, indexed, foreign key         |   |   |
| `number_of_guest` | integer       | not null                               |   |   |
| `listing_id`      | integer       | not null, indexed, foreign key         |   |   |
| `updated_at`      | datetime      | not null                               |   |   |
| `created_at`      | datetime      | not null                               |   |   |


# Review

| **column name** | **data type** | **details**                            |   |   |
|-----------------|---------------|----------------------------------------|---|---|
| `id`            | integer       | not null, indexed, unique, primary key |   |   |
| `user_id`       | integer       | not null, indexed, foreign key         |   |   |
| `rating`        | integer       | not null                               |   |   |
| `body`          | text          | not null                               |   |   |
| `listing_id`    | integer       | not null, indexed, foreign key         |   |   |
| `updated_at`    | datetime      | not null                               |   |   |
| `created_at`    | datetime      | not null                               |   |   |



