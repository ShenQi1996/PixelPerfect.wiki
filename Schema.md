# Postgres Database Schema
***

## `Users Table`
| **Column name**   | **Data Type**  | **Details**               |
|-------------------|----------------|---------------------------|
| `id`              | integer        | not null, primary key     |
| `email`           | string         | not null, indexed, unique |
| `firstname`       | string         | not null                  |
| `lastname`        | string         | not null                  |
| `username `       | string         | not null                  |
| `password_digest` | string         | not null                  |
| `session_token`   | string         | not null                  |
| `about_me`        | string         |                           |
| `created_at`      | datetime       | not null                  |
| `updated_at`      | datetime       | not null                  |
* index on `email, unique: true`

## `pictures Table`
| **Column name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `photo privacy` | boolean       | not null                       |
| `title`         | string        |                                |
| `description`   | text          |                                |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |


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

## `galleries Table`
| **Column name** | **Data Type** | **Details**              |
|-----------------|---------------|--------------------------|
| `id`            | integer       | not null, primary key    |
| `title`         | string        | not null                 |
| `description`   | text          |                          |
| `private or public `| boolean       | not null, true or false  |
| `owner_id`      | integer       | not null, indexed        |
| `created_at`    | datetime      | not null                 |
| `updated_at`    | datetime      | not null                 |
* foreign key is `owner_id`
* index on `owner_id`

## `likes Table`
| **Column name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `liker_id`      | integer       | not null, indexed, foreign key |
| `liked_photo_id` | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* index on `liker_id, likee_id` relationship and unique 
* foreign key is `liker_id as user`
* foreign key is `likeable_id as picture`

## `galleries & pictures Joints Table`
| **Column name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `picture_id`    | integer       | not null, indexed, foreign key |
| `galleries_id`   |  integer     | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* This is a joints table for pictures and galleries.    a picture can be in many galleries. 
* index on `picture_id, galleries_id   ` relationship and unique 
* foreign key is `picture_id as picture`
* foreign key is `galleries_id as galleries`