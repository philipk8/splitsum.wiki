# Database Schema

## `users`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key |
| `name`        | string    | not null      |
| `email`           | string    | not null, indexed, unique      |
| `password_digest` | string    | not null, unique               |
| `session_token`   | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* decided not to have avatar images for users; if i'd like an icon eventually, may just take the first letter of their names and make a circle icon out of it.
* name to be unique only in the friends table, where it's unique on the [`user_id`, `friend_id`] level. 

## `friendships`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key |
| `user_id`        | integer    | not null, indexed with friend_id, foreign key      |
| `friend_id`       | integer    | not null, indexed with user_id, foreign key      |
| `invite_confirmed`      | boolean  | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* indexed on [`user_id`, `friend_id`], unique: true
* how is invite going to be confirmed? email link? 
* by naming `user_id` and `friend_id` and not `friend_1` and `friend_2`, it means it's not a two way relationship. A current user can add a friend to their page, but the friend need not have the current user as a friend on their page. 

## `expense_detail`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key |
| `category`        | string    | not null, default: general    |
| `description`        | string    |     |
| `amount`           | decimal    | not null              |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* do default values go here too? should I set category?
* allow nulls for description to allow user to input quickly; can edit later
* currency datatype: money, decimal, numeric? use scale and precision? 
* leaving out date option for user 
* this table just holds the details of each expense, including amounts.

## `expenses`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key |
| `expense_id`           | integer    | not null, foreign key, indexed    |
| `author_id`           | integer    | not null, foreign key, indexed    |
| `expense_friend_id`           | integer    | not null, foreign key, indexed    |
| `paid_by_id`           | integer    | not null, foreign key, indexed              |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* default value for paid_by_id?
* leaving out other ways of splitting (will always be split evenly)

## `comments`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key |
| `body`           | string    | not null    |
| `commenter_id`  | integer | not null, indexed, foreign key |
| `expense_id`           | integer    | not null, indexed, foreign key              |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* [to consider `payments` table for bonus]
