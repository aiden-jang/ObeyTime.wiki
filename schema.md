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
| `address` | string | not null |
| `phoneNumber` | integer | not null |
| `hoursOfOperation` | string | not null |
| `website` | string | not null |
| `oaymentOption` | string | not null |
| `dressCode` | string | not null |
| `diningStyle` | string | not null |
| `cuisines` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

