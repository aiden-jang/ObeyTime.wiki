# Postgres Database Schema

## `users`
| column name | data type | details |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `restaurants`
| column name | data type | details |
| :--- | --- | :--- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `address` | string | not null, indexed, unique |
| `phone_number` | integer | not null, indexed, unique |
| `owner_id` | string | not null, indexed, foreign key |
| `hours_of_operation` | string | not null |
| `website` | string | not null |
| `payment_option` | string | not null |
| `price_range` | string | not null |
| `dining_tyle` | string | not null |
| `cuisines` | string | not null |
| `neighborhood` | string | not null |
| `parking_details` | string | not null |
| `description` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `owner_id` references `users`
* index on `address, unique: true`
* index on `phone_number, unique: true`