## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

* index on `username, unique: true`
* index on `session_token, unique: true`

## `athletes`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name  `      | string    | not null
`twitter_sentiment_positive` | integer    | not null
`twitter_sentiment_negative`   | integer    | not null
`twitter_handle` | string   | 
`jersey_number`   | integer    | not null
`team_name` | string    | not null
`position`   | string    | not null
`height` | integer   | not null
`weight`   | integer    | not null
`birthdate` | date    | not null
`birthplace`   | string    | 
`highschool` | string   | 
`college`   | string   | 
`games_played` | integer    | not null
`two_pointers_made`   | float    | not null
`two_pointer_percentage` | float  | not null
`three_pointers_made`   | float | not null
`three_point_percentage` | float | not null
`field_goal_percentage` | float | not null
`rebounds` | float | not null
`assists` | float | not null
`points_per_game` | float | not null
`turnovers` | float | not null
`steals` | float | not null
`blocks` | float | not null
`plus_minus_per_game` | float | not null
`symbol` | string| not null

* index on `symbol, unique: true`

## `accounts`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id  `      | integer   | not null, indexed, unique, foreign key
`total_value` | float  | not null
`experience`   | string    | not null
`percent_change` | float | not null

* index on `user_id`
* `user_id` references `users`


## `stocks`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`athlete_id  `      | integer    | not null, indexed, unique
`price` | integer    | not null
`quantity`   | integer    | not null

* index on `athlete_id`
* `athlete_id` references `athletes`

## `orders`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`type  `      | string    | not null
`number_of_shares` | integer    | not null
`account_id`   | integer   | not null, foreign key
`stock_id`   | integer    | not null, foreign key
`purchase_date` | date | not null
`purchase_price` | float | not null

* `account_id` references `accounts`
* `stock_id` references `stocks`

## `watchlists`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`account_id  `      | integer    | not null, indexed, foreign key
`date_added` | date    | not null
`stock_id`   | integer    | not null, indexed, foreign key

* index on `[:account_id, :stock_id], unique: true`
* `account_id` references `accounts`
* `stock_id` references `stocks`


## `user_stocks`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`account_id  `      | date   | not null
`stock_id  `      | integer   | not null
`number_of_shares  `      | integer   | not null
`value  `      | integer   | not null
`purchase_date  `      | date   | not null
`total_gain_loss  `      | integer   | not null
`last_price  `      | float   | not null
`percent_change  `      | float   | not null
`today_return` | float | not null
`equity` | float | not null



