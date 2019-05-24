# Backend Routes

## HTML 
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users` 
* `POST /api/users` - sign up

### `session`

* `POST /api/session` - log in 
*  `DELETE /api/session` - sign out 

### `restaurants`

* `GET /api/restaurants` - index of restaurants
* `GET /api/restaurants/:id` - shows a restaurant


### `reservations` 

* `GET /api/reservations` - shows reservations available to users (nested route)
* `POST /api/reservations` - creates reservations by user
* `DELETE` /api/reservations/:id`  - deletes reservation 

### `reviews`

* `GET /api/reviews` - shows reviews written by users (nested route)
* `POST /api/reviews` - creates review by user
* `DELETE /api/reviews/:id` - deletes review


