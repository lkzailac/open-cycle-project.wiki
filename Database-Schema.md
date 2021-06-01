## `Company`

| column name   | data type | details                   |
| -----------   | --------- | ------------------------- |
| id            | integer   | not null, primary key     |
| first_name|         string|                           |
| last_name|         string|                           |
| username      | string    | not null,                 |
| email         | string    | not null, unique          |
| buying_power  | integer   | not null, unique          |
| hashedPassword| string    | not null, unique          |
