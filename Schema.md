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
| `keywords`      | string        | not null, true, or false       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `gallerie_id`   | integer       | indexed, foreign key           |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* index on `user_id, gallerie_id`
* foreign key are `user_id, gallerie_id`
* `keywords` are tags that we use to search

## `follows Table`
| **Column name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `follower_id`   | integer       | not null, indexed, foreign key |
| `followee_id`   | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* foreign key are `follower_id, followee_id`
* index on `follower_id, followee_id` relationship and unique 



## `gallerie Table`
| **Column name** | **Data Type** | **Details**              |
|-----------------|---------------|--------------------------|
| `id`            | integer       | not null, primary key    |
| `title`         | string        | not null                 |
| `description`   | text          |                          |
| `visbility`     | boolean       | not null, true or false  |
| `owner_id`      | integer       | not null, indexed        |
| `created_at`    | datetime      | not null                 |
| `updated_at`    | datetime      | not null                 |
* foreign key is `owner_id`
* index on `owner_id`


