Welcome to the OpenCounter wiki!

### Users
| column | Data Type | Constraint|
| --- | --- | --- |
|id	| integer |	not null, primary key |
|username	| string 	| not null, indexed, unique | 
|email	| string	| not null
|fname	| string	| not null
|lname	| string	| not null
|password_digest	| string	| not null |

### Restaurants
| column | Data Type | Constraint|
| --- | --- | --- |
|id 	| integer	| not null, primary key |
|name	| string	| not null |
|address	| string	| not null |
|city	| string	| not null, indexed |
|zip	| integer	| not null, indexed |
|phone_number	| integer	| not null |
|price_range	| integer	| not null, indexed |
|description	| text	| not null |
|open_time	time	| not null |
|close_time	time	| not null |
|capacity	| integer	| not null |

### Reservations
| column | Data Type | Constraint|
| --- | --- | --- |
|id	| integer	| not null, primary key |
|user_id	| integer	| not null, foreign key, indexed |
|restaurant_id	| integer	| not null, foreign key, indexed |
|start_datetime	| datetime	| not null |
|end_datetime	| datetime	| not null |
|table_size	| integer	| not null |

### Reviews
| column | Data Type | Constraint|
| --- | --- | --- |
|id	| integer	| not null, primary key |
|user_id	| integer	| not null, foreign key, indexed |
|restaurant_id	| integer	| not null, foreign key, indexed |
|overall_rating	| integer	| not null |
|food_rating	| integer	| not null |
|ambiance_rating	| integer	| not null |
|value_rating	| integer	| not null |
|body	|text	 |

### Favorites
| column | Data Type | Constraint|
| --- | --- | --- |
|id	| integer	| not null, primary key |
|user_id	| integer	| not null, foreign key, indexed |
|restaurant_id	| integer	| not null, foreign key, indexed |
