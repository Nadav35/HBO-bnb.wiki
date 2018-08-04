**Users**

| column name        | date type           | details  |
| ------------- |:-------------:| -----:|
| id              | integer  | not null, primary key     |
| first name      | string   |   not null, indexed       |
| last name       | string   | not null, indexed         |
| email           | string   | not null, indexed, unique |
| img_url         | string   | optinal                 |
| password_digest | string   | not null                  |
| session token   | string   | not null, indexed, unique |
| created_at      | datetime | not null                  |
| updates at      | datetime | not null                  |


**Bookings**

| column name        | date type           | details  |
| ------------- |:-------------:| -----:|
| id              | integer  | not null, primary key     |
| start date      | date   |   not null, indexed       |
| end date       | date   | not null, indexed         |
| guests           | integer   | not null, indexed, |
| price         | integer     | not null, indexed         |
| spot_id     | integer | not null                  |
| booker_id    | integer | not null                  |
| created_at      | datetime | not null                  |
| updates at      | datetime | not null                  |

**Spots**

| column name        | date type           | details  |
| ------------- |:-------------:| -----:|
| id              | integer  | not null, primary key     |
| title      | string   |   not null, indexed       |
| description      | text   | not null, indexed         |
| owner_id           | integer   | not null, indexed |
| spot img_url         | string   | optional                  |
| location      | text | not null                  |
| availability | date | not null, indexed |
| price      | integer | not null |
| created_at | datetime | not null |
| updates at | datetime | not null |

**Reviews**

| column name        | date type           | details  |
| ------------- |:-------------:| -----:|
| id              | integer  | not null, primary key     |
| rating              | integer  | not null    |
| description              | text  | optional   |
| reviewer_id     | integer   |   not null, indexed, foreign key       |
| spot_id      | integer   | not null, indexed, foreign key        |
| created_at      | datetime | not null                  |
| updates at      | datetime | not null                  |
