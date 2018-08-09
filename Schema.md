**Users**

| column name        | date type           | details  |
| ------------- |:-------------:| -----:|
| `id`             | integer  | not null, primary key     |
| `username`       | string   | not null, indexed, unique |
| `email`          | string   | not null, indexed, unique |
| `img_url`        | string   | not null, indexed         |
| `password_digest`| string   | not null, indexed         |
| `session_token`  | string   | not null, indexed, unique |
| `created_at`     | datetime | not null                  |
| `updated_at`     | datetime | not null                  |

* index on `username, unique: true`
* index on `session_token, unique: true`
* index on `email, unique: true`

**Bookings**

| column name        | date type           | details  |
| ------------- |:-------------:| -----:|
| `id`         | integer  | not null, primary key          |
| `start_date` | datetime |   not null, indexed            |
| `end_date`   | datetime | not null, indexed              |
| `num_guests` | integer  | not null, indexed,             |
| `spot_id`    | integer  | not null, foreign key, indexed |
| `booker_id`  | integer  | not null, foreign key, indexed |
| `created_at` | datetime | not null                       |
| `updated_at` | datetime | not null                       |

* `spot_id` references `spots`
* `booker_id` references `users`

**Spots**

| column name        | date type           | details  |
| ------------- |:-------------:| -----:|
| `id`         | integer  | not null, primary key     |
| `title`      | string   | not null, indexed, unique |
| `description`| text     | not null, indexed         |
| `owner_id`   | integer  | not null, indexed         |
| `img_url`    | string   | not null, indexed         |
| `lng`        | float    | not null, indexed         |
| `lat`        | float    | not null, indexed         |
| `location`   | string   | not null, indexed         |
| `price`      | float    | not null, indexed         |
| `created_at` | datetime | not null                  |
| `updated_at` | datetime | not null                  |

* index on `title, unique: true`
* index on `[:lng, :lat], unique: true`
* `owner_id` references `users`

**Reviews**

| column name        | date type           | details  |
| ------------- |:-------------:| -----:|
| `id`          | integer  | not null, primary key          |
| `rating`      | integer  | not null, indexed              |
| `description` | text     |                                |
| `reviewer_id` | integer  | not null, indexed, foreign key |
| `spot_id`     | integer  | not null, indexed, foreign key |
| `created_at`  | datetime | not null                       |
| `updated_at`  | datetime | not null                       |

* index on `[:reviewer_id, :spot_id], unqiue: true`
* `reviewer_id` references `users`
* `spot_id` references `spots`
