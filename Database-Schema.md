- [`Users`](#users)
- [`Bookings`](#bookings)
- [`Spots`](#spots)
- [`Photos`](#photos)
- [`Reviews`](#reviews)
- [`Amenities`](#amenities)
- [`SpotAmenities`](#spotamenities)

## `Users`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| username | varchar(30) | not null, unique |
| email | varchar(256) | not null, unique |
| hashedPassword | bytea | not null |
| firstName | varchar(64) | not null |
| lastName | varchar(64) | not null |
| profileImageUrl | varchar(256) |  |
| isHost | binary | not null |
| createdAt | timestamptz | not null |
| updatedAt | timestamptz | not null |
<br>

## `Bookings`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| startDate | date | not null |
| endDate | date | not null |
| spotId | integer | not null, foreign key; references `Spots` |
| userId | integer | not null, foreign key; references `Users` |
| createdAt | timestamptz | not null |
| updatedAt | timestamptz | not null |
<br>

## `Spots`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| name | varchar(128) | not null |
| description | text | not null |
| price | money | not null |
| checkIn | time | not null |
| checkOut | time | not null |
| cancellationPolicy | integer | not null |
| onArrival | integer | not null |
| minStay | integer | not null (number of nights) |
| bookingPeriod | integer | not null (number of months) |
| maxGuests | integer | not null |
| walk | integer | not null |
| shelterIsProvided | boolean | not null |
| shelterType | integer | not null |
| hostId | integer | not null, foreign key; references `Users` |
| createdAt | timestamptz | not null |
| updatedAt | timestamptz | not null |
<br>

## `Photos`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| url | varchar(256) | not null |
| spotId | integer | not null, foreign key; references `Spots` |
| createdAt | timestamptz | not null |
| updatedAt | timestamptz | not null |
<br>

## `Reviews`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| text | text | not null |
| spotId | integer | not null, foreign key; references `Spots` |
| userId | integer | not null, foreign key; references `Users` |
| createdAt | timestamptz | not null |
| updatedAt | timestamptz | not null |
<br>

## `Amenities`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| description | varchar(32) | not null |
| createdAt | timestamptz | not null |
| updatedAt | timestamptz | not null |
<br>

## `SpotAmenities`
Translation table between `Spots` and `Amenities`
| column name | data type | details |
| :- | :- | :- |
| id | integer | not null, primary key |
| spotId | integer | not null, foreign key; references `Spots` |
| amenityId | integer | not null, foreign key; references `Amenities` |
| createdAt | timestamptz | not null |
| updatedAt | timestamptz | not null |
<br>
