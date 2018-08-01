**Users**

| column name        | date type           | details  |
| ------------- |:-------------:| -----:|
| id              | integer  | not null, primary key     |
| first name      | string   |   not null, indexed       |
| last name       | string   | not null, indexed         |
| email           | string   | not null, indexed, unique |
| birthday        | date     | not null, indexed         |
| img_url         | string   | optional                  |
| password_digest | string   | not null                  |
| session token   | string   | not null, indexed, unique |
| created_at      | datetime | not null                  |
| updates at      | datetime | not null                  |

**Booking**

| column name        | date type           | details  |
| ------------- |:-------------:| -----:|
| id              | integer  | not null, primary key     |
| start date      | date   |   not null, indexed       |
| end date       | date   | not null, indexed         |
| guests           | integer   | not null, indexed, |
| price         | integer     | not null, indexed         |
| cleaning fee         | integer   | not null                  |
| service fee | integer   | not null                  |
| Occupancy taxes and fees   | integer   | not null |
| total cost | integer | not null, indexed
| created_at      | datetime | not null                  |
| updates at      | datetime | not null                  |

**Spots**

| column name        | date type           | details  |
| ------------- |:-------------:| -----:|
| id              | integer  | not null, primary key     |
| title      | string   |   not null, indexed       |
| description      | text   | not null, indexed         |
| owner           | string   | not null, indexed |
| owner img_url        | string     | not null        |
| spot img_url         | string   | not null                  |
| spot info | array   | not null, indexed                  |
| Amenities   | array   | not null, indexed|
| location      | text | not null                  |
| reviews      | text | optional                  |
| availability | date | not null, indexed |
| cancellation policy | text | not null |
| created_at | integer | not null |
| updates at | integer | not null |

**Reviews**

| column name        | date type           | details  |
| ------------- |:-------------:| -----:|
| id              | integer  | not null, primary key     |
| user_id     | integer   |   not null, indexed, foreign key       |
| spot_id      | integer   | not null, indexed, foreign key        |
| created_at      | datetime | not null                  |
| updates at      | datetime | not null                  |