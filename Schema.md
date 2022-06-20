### Users

| col_name      | date_type     | details  |
| ------------- |:-------------:| -----:|
| id            | integer       | primary key, not null|
| email         | string        | indexed, unique, not null |
| username      | string        |    indexed |
| password_digest| string       | not null |
| session_token | string        | not null |

### Channels

| col_name      | date_type     | details  |
| ------------- |:-------------:| -----:|
| id            | integer       | primary key, not null|
| creator_id    | integer        | foreign key, not null |
| name         | string        |  indexed, not null, unique |

### Messages

| col_name      | date_type     | details  |
| ------------- |:-------------:| -----:|
| id            | integer       | primary key, not null|
| text          | text        | not null |
| user_id       | integer        |  foreign key, not null |

### Groups

| col_name      | date_type     | details  |
| ------------- |:-------------:| -----:|
| id            | integer       | primary key, not null|

### Subscriptions

| col_name      | date_type     | details  |
| ------------- |:-------------:| -----:|
| id            | integer       | primary key, not null|
| subscribable_id  | integer        | foreign key, not null |
| user_id       | integer        |  foreign key, not null |
