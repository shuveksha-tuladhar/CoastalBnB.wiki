# Database schema

### `Users`

| column name       | data type| details                   |
|-------------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `username`        | string   | not null, unique, indexed |
| `email`           | string   | not null, unique, indexed |
| `passwordHash`    | string   | not null                  |
| `phoneNumber`     | string   | not null                  |
| `avatarUrl`       | string   | null                      |
| `createdAt`       | datetime | not null                  |
| `updatedAt`       | datetime | not null                  |
 
+ **hasMany** `Properties`
+ **hasMany** `Bookings`
+ **hasMany** `Reviews`

### `Properties`

| column name     | data type| details                   |
|-----------------|----------|---------------------------|
| `id`            | integer  | not null, primary key     |
| `userId`        | integer  | not null, foreign key     |
| `address`       | string   | not null                  |
| `city`          | string   | not null                  |
| `state`         | string   | null                      |
| `country`       | string   | not null                  |
| `zipcode`       | string   | null                      |
| `name`          | string   | not null                  |
| `description`   | string   | null                      |
| `price`         | string   | not null                  |
| `bedrooms`      | integer  | not null                  |
| `baths`         | integer  | not null                  |
| `maxGuest`      | integer  | not null                  |
| `createdAt`     | datetime | not null                  |
| `updatedAt`     | datetime | not null                  |

+ **hasMany** `Bookings`
+ **hasMany** `PropertyImages`
+ **hasMany** `Reviews`
+ **belongsTo** `Users`
+ **belongsToMany** `Amenities` through `PropertyAmenities`

### `Bookings`

| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `userId`      | integer  | not null, foreign key |
| `propertyId`  | integer  | not null, foreign key |
| `startDate`   | datetime | not null              |
| `endDate`     | datetime | not null              |
| `createdAt`   | datetime | not null              |
| `updatedAt`   | datetime | not null              |

+ **belongsTo** `Users`
+ **belongsTo** `Properties`

### `PropertyImages`

| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `propertyId` | integer  | not null, foreign key |
| `url`         | string   | not null              |

+ **belongsTo** `Properties`

### `Amenities`

| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `description` | string   | not null              |
| `isActive`    | Boolean  | not null              |

+ **belongsToMany** `Properties` through `PropertyAmenities`

### `Reviews`

| column name   | data type| details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `userId`      | integer  | not null, foreign key |
| `propertyId`  | integer  | not null, foreign key |
| `review`      | text     |                       |
| `rating`      | integer  | not null              |
| `createdAt`   | datetime | not null              |
| `updatedAt`   | datetime | not null              |

+ **belongsTo** `Users`
+ **belongsTo** `Properties`