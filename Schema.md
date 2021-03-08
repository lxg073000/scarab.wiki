# Postgres Database Schema

## users

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## users
|column name|data type|details|
|-----------|---------|-------|
|ID|Integer|not null, primary key|
|Username | String | not null, unique, indexed|
|Email | String | not null, unique, indexed|
|Password_digest | String | not null|
|Profile_picture | String | |
|session_token | String | not null, unique, indexed|
|Created_at | Datetime | not null|
|Updated_at | Datetime | not null|

* Has_many: workouts
* Has_many: followers
* Has_many: followed_users
* Has_many: liked_routes
* Has_many: routes_liked

## Workouts
|column name|data type|details|
|-----------|---------|-------|
|ID | Integer | not null, primary key|
|Athlete_id | Integer | not null, foreign key, indexed|
|Activity | String|
|Description | String|
|Photo | String|
|Difficulty | Integer | inclusion: in: 1, 2, 3, 4, 5 |
|Privacy | String | inclusion: in: private, followers, all|
|Created_at | Datetime | not null|
|Updated_at | Datetime | not null|

* Belongs_to: user
* Has_one: route
*Has_many: likes
*Has_many: followers

## Routes
|column name|data type|details|
|-----------|---------|-------|
|Primary_key | Integer | not null, primary key|
|Name | String | not null|
|Workout_id | Integer | not null, foreign key, indexed|
|Start_latitude | Decimal | not null, :precision=>10, :scale=>6|
|Start_longitude | Decimal | not null, :precision=>10, :scale=>6|
|Favorite | Boolean | default: false|
|Privacy | String | not null | inclusion: in: private, followers, all|
|Created_at | Datetime | not null|
|Updated_at | Datetime | not null|

* Belongs_to: Workout
* Has_many: segments
* Has_many: likes
*Has_many: comments

## Segments
|column name|data type|details|
|-----------|---------|-------|
|ID | Integer | not null, primary key|
|Route_id | Integer | not null, foreign key, indexed|
|Start_waypoint_id | Integer | not null, foreign key, indexed|
|End_waypoint_id | Integer | not null, foreign key, indexed|
|Workout_id | Integer | not null, foreign key, indexed|
|Created_at | Datetime | not null|
|Updated_at | Datetime | not null|

*Belongs_to: route
*Has_one: start_wp
*Has_one: end_wp


## Waypoints
|column name|data type|details|
|-----------|---------|-------|
|ID | Integer | not null, primary key|
|Latitude | Decimal | not null, :precision=>10, :scale=>6|
|Longitude | Decimal | not null :precision=>10, :scale=>6|
|Created_at | Datetime | not null|
|Updated_at | Datetime | not null|

* Belongs_to: segment

## Likes
|column name|data type|details|
|-----------|---------|-------|
|ID | Integer | not null, primary key|
|Route_id | Integer | not null, foreign key, indexed|
|Liker_id | Integer | not null, foreign key, indexed|
|Created_at | Datetime | not null|
|Updated_at | Datetime | not null|

* Belongs_to: route
* Belongs_to: liker

## Comments
|column name|data type|details|
|-----------|---------|-------|
|Primary_key | Integer | not null, primary key|
|Route_id | Integer | not null, foreign key, indexed|
|Commenter_id | Integer | not null, foreign key, indexed|
|Body | String | not null|
|Created_at | Datetime | not null|
|Updated_at | Datetime | not null|

* Belongs_to: route
* Belongs_to: commenter

## Navigate (Joins Route/Segment)
|column name|data type|details|
|-----------|---------|-------|
|Primary_key | Integer | not null, primary key|
|Route_id | Integer | not null, foreign key, indexed|
|Segment_id | Integer | not null, foreign key, indexed|
|Created_at | Datetime | not null|
|Updated_at | Datetime | not null|