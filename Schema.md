# Postgres Database Schema
***

## `Users Table`
| **Column name**   | **Data Type**  | **Details**               |
|-------------------|----------------|---------------------------|
| `id`              | integer        | not null, primary key     |
| `email`           | string         | not null, indexed, unique |
| `password_digest` | string         | not null                  |
| `session_token`   | string         | not null                  |
| `about_me`        | string         |                           |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |
* index on `email, unique: true`

## `picture Table`
| **Column name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `photo privacy` | boolean       | not null                       |
| `title`         | string        |                                |
| `description`   | text          |                                |
| `keywords`      | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `gallerie_id`  | integer       | indexed, foreign key           |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* index on `user_id, gallerle_id`
* foreign key are `user_id, gallerle_id`
* keywords are tags that we use to search

