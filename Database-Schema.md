## **`User Table`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `**username**`, unique: true
* index on `**session_token**`, unique: true


## **`Account Table`**

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| account_number | integer   | not null              |
| balance        | integer   | not null              |
| user_id        | integer   | not null, foreign key |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

* index on `**user_id**`, unique: true

## **`Transaction Table`**

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| payer_id           | integer   | not null, foreign key |
| recipient_id       | integer   | not null, foreign key |
| created_at         | datetime  | not null              |
| updated_at         | datetime  | not null              |
| transaction_amount | integer   | not null              |

* index on `**payer_id**`
* index on `**recipient_id**`