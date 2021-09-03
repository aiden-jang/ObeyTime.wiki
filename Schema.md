# Postgres Database Schema

## `users`
| **column_name** | data_type | details |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `email, unique: true`
* index on `session_token, unique: true`

## `restaurants`
| column_name | data_type | details |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `address` | string | not null, indexed, unique |
| `phone_number` | integer | not null, indexed, unique |
| `hours` | string | not null |
| `payment_option` | string | not null |
| `price_range` | string | not null |
| `dining_tyle` | string | not null |
| `cuisine` | string | not null |
| `neighborhood` | string | not null |
| `parking_details` | string | not null |
| `description` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `name`
* index on `address, unique: true`
* index on `phone_number, unique: true`

## `reservations`
| column_name | data_type | details |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `restaurant_id` | integer | not null, indexed, foreign key |
| `phone_number` | integer | not null |
| `email` | string | not null |
| `party_size` | integer | not null |
| `end_date` | date | not null |
| `start_date` | date | not null |
| `time` | time | not null |
| `special_request` | text | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `owner_id` references `users`
* `restaurant_id` references `restaurants`

## `reviews`
| column_name | data_type | details |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `restaurant_id` | integer | not null, indexed, foreign key |
| `body` | text | not null |
| `rating_overall` | integer | not null |
| `rating_food` | integer | not null |
| `rating_service` | integer | not null |
| `rating_ambience` | integer | not null |
| `rating_value` | integer | not null |
| `noise_level` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* `restaurant_id` references `restaurants`

## `favorites`
| column_name | data_type | details |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `restaurant_id` | integer | not null, indexed, foreign key |
| `party_size` | integer | not null |
| `date` | date | not null |
| `time` | time | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `owner_id` references `users`
* `restaurant_id` references `restaurants`