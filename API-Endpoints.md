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

### `propertyimages`  
`POST /api/propertyimages` - creates a new property image\
`PUT /api/propertyimages/:id` - edits a property image

### `bookings`  
`GET /api/bookings` - returns list of all bookings by user\
`GET /api/bookings/:id` - returns a single booking\
`GET /api/bookings/:id` - edits a booking listing\
`POST /api/bookings` -  creates a new booking\
`PUT /api/bookings/:id` - updates a booking listing\
`DELETE /api/bookings/:id` - deletes a booking listing

### `reviews`  
`GET /api/reviews` - returns all the reviews\ 
`GET /api/reviews/:id` - returns a review by id\
`GET /api/reviews/:id` - returns a review by id to edit\
`POST /api/reviews` - creates a new review\ 
`PUT /api/reviews/:id` - updates a review\
`DELETE /api/review/:id` - deletes a review
