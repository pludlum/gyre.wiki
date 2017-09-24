## Database Schema

### `users`
| **Name**         | **Data type** | **Constraints**  |
| -------------    |:-------------:| :-----:|
| `id`             | integer       | not null, primary key |
| `username`       | string        | not null, indexed, unique |
| `img_url`        | string        | not null |
| `password_digest`| string        | not null |
| `session_token`  | string        | not null, indexed, unique |
| `created_at`     | datetime      | not null |
| `updated_at`     | datetime      | not null |


### `poets`
| **Name**         | **Data type** | **Constraints**  |
| -------------    |:-------------:| :-----:|
| `id`             | integer       | not null, primary key |
| `fname`          | string        | not null |
| `lname`          | string        | not null |
| `img_url`        | string        | not null |
| `banner_url`         | string        | not null |
| `created_at`     | datetime      | not null |
| `updated_at`     | datetime      | not null |

### `poems`
| **Name**         | **Data type** | **Constraints**  |
| -------------    |:-------------:| :-----:|
| `id`             | integer       | not null, primary key |
| `title`          | string        | not null, indexed, unique |
| `body`           | text          | not null |
| `lines`          | array         | not null |
| `line_count`     | integer       | not null |
| `author`         | string        | not null |
| `author_id`      | integer       | not null, indexed, foreign key |
| `created_at`     | datetime      | not null |
| `updated_at`     | datetime      | not null |
+ `lines` is an array of strings - the 'body' of the poem
+ `author_id` references `poets`


### `annotations`
| **Name**         | **Data type** | **Constraints**  |
| -------------    |:-------------:| :-----:|
| `id`             | integer       | not null, primary key |
| `body`           | text          | not null |
| `start_idx`      | integer       | not null |
| `end_idx`        | integer       | not null |
| `poem_id`        | integer       | not null, indexed, foreign key |
| `user_id`        | integer       | not null, indexed, foreign key |
| `source_text`    | text          | not null |
| `rating`         | integer       | not null |
| `created_at`     | datetime      | not null |
| `updated_at`     | datetime      | not null |
+ `start_idx` and `end_idx` are integers marking the start and end of an annotation on the `lines` of a `poem`
+ `poem_id` references `poems`
+ `user_id` references `users`

### `votes`
| **Name**         | **Data type** | **Constraints**  |
| -------------    |:-------------:| :-----:|
| `id`             | integer       | not null, primary key |
| `user_id`        | integer       | not null, indexed, foreign key |
| `annotation_id`  | integer       | not null, indexed, foreign key |
| `value`          | integer       | not null, indexed|
| `created_at`     | datetime      | not null |
| `updated_at`     | datetime      | not null |
+ `user_id` references `users`
+ `annotation_id` references `annotations`
+ `index on [:annotation_id, :user_id], unique: true]

### `comments`
| **Name**         | **Data type** | **Constraints**  |
| -------------    |:-------------:| :-----:|
| `id`             | integer       | not null, primary key |
| `body`           | text          | not null |
| `annotation_id`  | integer       | not null, indexed, foreign key |
| `user_id`        | integer       | not null, indexed, foreign key |
| `created_at`     | datetime      | not null |
| `updated_at`     | datetime      | not null |
+ `poem_id` references `poems`
+ `user_id` references `users`