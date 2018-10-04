## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique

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
`two_pointers_made`   | integer    | not null
`two_pointer_percentage` | integer   | not null
`three_pointers_made`   | integer | not null
`three_point_percentage` | integer | not null
`field_goal_percentage` | integer | not null
`rebounds` | integer | not null
`assists` | integer | not null
`points_per_game` | integer | not null
`turnovers` | integer | not null
`steals` | integer | not null
`blocks` | integer | not null
`plus_minus_per_game` | integer | not null
`symbol` | string| not null

## `accounts`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id  `      | integer   | not null, indexed, unique
`total_value` | integer  | not null
`experience`   | string    | not null
`percent_gain` | integer | not null


## `stocks`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`athlete_id  `      | integer    | not null, indexed, unique
`price` | integer    | not null
`symbol`   | string    | not null, indexed, unique
`quantity`   | integer    | not null

## `orders`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`type  `      | string    | not null
`number_of_shares` | integer    | not null
`account_id`   | integer   | not null
`stock_id`   | integer    | not null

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



