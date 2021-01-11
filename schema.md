# Database Schema

## `users`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `username`        | string    | not null, indexed, unique      |
| `email`           | string    | not null, indexed, unique      |
| `password_digest` | string    | not null, unique               |
| `session_token`   | string    | not null, indexed, unique      |
| `activatable_id`        | integer    | optional, indexed, foreign key       |
| `activatable_type`        | string    | optional     |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `presentation_url` is the url from which participants can respond to a user's active poll / survey
* `activatable_id`/`type` represents a polymorphic belongs_to association with the user's active poll / survey (if I merge polls / surveys would not to be polymorphic)

## `polls`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `title`           | string    | not null    |
| `type`           | string    | not null               |
| `ord`           | integer    | not null               |
| `locked`           | boolean    | not null, default false               |
| `allow_changes`       | boolean    | not null, default true      |
| `allow_anonymous`     | boolean   | not null, default false | 
| `num_responses_allowed`       | integer    | not null, default 1      |
| `user_id`        | integer    | not null, indexed, foreign key      |
| `group_id`       | integer    | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
| `image_url`           | string    | (bonus), optional              |
| `survey_id`       | integer    | (bonus) optional, indexed, foreign key / possibly self-join      |
| `current_run_id`       | integer    | (bonus) indexed, foreign key      |
* `current_run_id` points to the run that responses to a poll at any given moment should belong to
* type: the type of poll, such as word choice, open-ended, clickable image, or possibly survey 
* ord: location / index of poll within group

## `answer_options`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `key`           | string    | not null    |
| `body`           | string    | not null    |
| `correct`           | boolean    | not null, default false              |
| `poll_id`        | integer    | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
| `region`   | string | (bonus) optional |
* `key` is the letter of the option, so we have consistent ordering 
* `region` is the corresponding region of a clickable image poll --> x1, y1, x2, y2


## `responses`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `body`           | string    | not null    |
| `presentation_participant_id`  | integer | not null, indexed, foreign key |
| `poll_id`           | integer    | not null, indexed, foreign key              |
| `answer_option_id`        | integer    | (optional) indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
| `run_id`        | integer    | (bonus) not null, indexed, foreign key      |

## `groups`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `title`           | string    | not null    |
| `user_id`         | integer    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `unregistered_participants`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `participant_session_token`           | string    | not null, indexed         |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* allows an unregistered participant to have persistent responses and screen names

## `presentation_participants`
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `screen_name`           | string    | optional    |
| `participatable_id`           | integer    | not null, index, foreign key         |
| `participatable_type`           | string    | not null, index      |
| `presenter_id`           | integer    | not null, index, foreign key         |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* essentially a joins table between polymorphic participants (either users or unregistered_participants) and presentations with optional screen name
* [participatable_id, presenter_id] is unique

## `runs` (bonus)
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `title`           | string    | not null    |
| `poll_id`    | integer | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `poll_reports` (bonus)
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `poll_id`           | integer    | not null, indexed, foreign key    |
| `report_id`           | integer    | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* joins table between polls and and reports
* [`poll_id`, `report_id`] is unique

## `reports` (bonus)
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `title`           | string    | not null    |
| `type`           | string    | not null    |
| `all_runs`       | boolean  | not null, default false |
| `user_id`        | integer    | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `surveys` (bonus)
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `title`           | string    | not null    |
| `ord`           | integer    | not null               |
| `locked`           | boolean    | not null, default false               |
| `allow_anonymous`       | boolean    | not null, default false      |
| `num_responses_allowed`       | integer    | not null, default 1      |
| `user_id`        | integer    | not null, indexed, foreign key      |
| `group_id`       | integer    | not null, indexed, foreign key      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* might merge with polls

## `votes` (bonus)
| column name     | date type | details                        |
|-----------------|:-----------|:--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `value`           | integer    | not null    |
| `response_id`        | integer    | not null, indexed, foreign key      |
| `participatable_id`           | integer    | not null, index, foreign key         |
| `participatable_type`           | string    | not null, index      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `value` is 1 or -1 (upvote or downvote)
* [participatable_id, response_id] is unique