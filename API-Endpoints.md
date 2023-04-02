# API Endpoints

### `users`  
`GET /api/users/:id` - returns the user information by userid\
`POST /api/signup` - sign up\
`POST /api/login` - log in\
`POST /api/logout` - log out

### `properties`  
`GET /api/properties` - returns list of properties\
`GET /api/properties/:id` - returns the property by id\
`POST /api/properties` - creates a new property listing\
`PUT /api/properties/:id` - edit a property listing\
`DELETE /api/properties/:id` - remove a property listing

### `bookings`  
`POST /api/bookings` - make a reservation  
`GET /api/bookings/new` - make a reservation  

### `reviews`  
`POST /api/reviews` - make a review  
`GET /api/reviews` - return reviews 