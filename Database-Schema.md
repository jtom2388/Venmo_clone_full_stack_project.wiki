## **`user_table`**

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique          |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on **`username`**, unique: true
* index on **`session_token`**, unique: true


## **`account_table`**

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `account_number` | integer   | not null, unique      |
| `balance`        | float     | not null              |
| `user_id`        | integer   | not null, foreign key |
| `created_at`     | datetime  | not null              |
| `updated_at`     | datetime  | not null              |

* index on **`user_id`**, unique: true

## **`transaction_table`**

| column name          | data type | details               |
|----------------------|-----------|-----------------------|
| `id`                 | integer   | not null, primary key |
| `payer_id`           | integer   | not null, foreign key |
| `recipient_id`       | integer   | not null, foreign key |
| `created_at`         | datetime  | not null              |
| `updated_at`         | datetime  | not null              |
| `transaction_amount` | integer   | not null              |
| `body`               | string    | not null              |

* index on **`payer_id`**
* index on **`recipient_id`**

## **`request_table`**

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `requestor_id`   | integer   | not null, foreign key, indexed |
| `requestee_id`   | integer   | not null, foreign key, indexed |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |
| `request_amount` | integer   | not null                       |
| `body`           | string    | not null                       |

* index on **`requestor_id`**
* index on **`requestee_id`**

## **`Friends Table`**

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, foreign key, indexed |
| `friend_id`   | integer   | not null, foreign key, indexed |

* index on **`user_id`**
* index on **`friend_id`**