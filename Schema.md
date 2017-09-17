## Database Schema

#### `users`
| **Name**         | **Data type** | **Constraints**  |
| -------------    |:-------------:| :-----:|
| `id`             | integer       | not null, primary key |
| `username`       | string        | not null, indexed, unique |
| `img_url`        | string        | not null |
| `password_digest`| string        | not null |
| `session_token`  | string        | not null, indexed, unique |
| `created_at`     | datetime      | not null |
| `updated_at`     | datetime      | not null |


#### `Poets`
| **Name**         | **Data type** | **Constraints**  |
| -------------    |:-------------:| :-----:|
| `id`             | integer       | not null, primary key |
| `title`          | string        | not null, indexed, unique |
| `lines`          | array         | not null |
| `created_at`     | datetime      | not null |
| `updated_at`     | datetime      | not null |

#### `poems`
| **Name**         | **Data type** | **Constraints**  |
| -------------    |:-------------:| :-----:|
| `id`             | integer       | not null, primary key |
| `name`           | string        | not null, indexed, unique |
| `bio`            | text          | not null |
| `author_id`      | integer       | not null, indexed, foreign key |
| `created_at`     | datetime      | not null |
| `updated_at`     | datetime      | not null |
+ `author_id` references `poets`

