# Database Schema

## ```users```

| column name     | data type     | details     |
|-----------------|:-------------:| ------------|
| ```id```        | integer       | not null, primary key|
| ```username```  | string        | not null, indexed |
|```password_digest``` | string   | not null |
|```session_token```| string | not null, indexed, unique |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

## ```products```

| column name     | data type     | details     |
|-----------------|:-------------:| ------------|
| ```id```        | integer       | not null, primary key|
| ```title```     | string        | not null
| ```price```     | float         | not null
| ```description```| string | not null |
| ```seller_id``` | integer | not null, foreign key |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

  * ```seller_id``` references ```users```

## ```comments```

| column name     | data type     | details     |
|-----------------|:-------------:| ------------|
| ```id```        | integer       | not null, primary key|
| ```body```        | string       | not null |
| ```user_id``` | integer | not null, foreign key |
| ```product_id``` | integer | not null, foreign key |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |

## ```carts```

| column name     | data type     | details     |
|-----------------|:-------------:| ------------|
| ```id```        | integer       | not null, primary key|
| ```user_id``` | integer | not null, foreign key |
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |


## ```cart_items```

| column name     | data type     | details     |
|-----------------|:-------------:| ------------|
| ```id```        | integer       | not null, primary key|
| ```cart_id```        | integer       | not null, foreign key|
| ```user_id```        | integer       | not null, foreign key|
| ```created_at``` | datetime | not null |
| ```updated_at``` | datetime | not null |
