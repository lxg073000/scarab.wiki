# Postgres Database Schema

## users
|column name|data type|details|
|-----------|---------|-------|
|id|Integer|           not null, primary key|
|username | String | not null, unique, indexed|
|umail | String | not null, unique, indexed|
|password_digest | String | not null|
|profile_picture | String | |
|session_token | String | not null, unique, indexed|
|created_at | Datetime | not null|
|updated_at | Datetime | not null|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

* Has_many: workouts
* Has_many: followers
* Has_many: followed_users
* Has_many: liked_routes
* Has_many: routes_liked

## Workouts
|column name|data type|details|
|-----------|---------|-------|
|id | Integer | not null, primary key|
|athlete_id | Integer | not null, foreign key, indexed|
|activity | String|
|description | String|
|photo_url | String|
|difficulty | Integer | inclusion: in: 1, 2, 3, 4, 5 |
|privacy | String | inclusion: in: private, followers, all|
|created_at | Datetime | not null|
|updated_at | Datetime | not null|

* index on athlete_id, unique: true

* Belongs_to: user
* Has_one: route
* Has_many: likes
* Has_many: followers

## Routes
|column name|data type|details|
|-----------|---------|-------|
|primary_key | Integer | not null, primary key|
|name | String | not null|
|workout_id | Integer | not null, foreign key, indexed|
|start_latitude | Decimal | not null, :precision=>10, :scale=>6|
|start_longitude | Decimal | not null, :precision=>10, :scale=>6|
|favorite | Boolean | default: false|
|privacy | String | not null | inclusion: in: private, followers, all|
|created_at | Datetime | not null|
|updated_at | Datetime | not null|

* index on workout_id, unique: true

* Belongs_to: Workout
* Has_many: segments
* Has_many: likes
* Has_many: comments

## Segments
|column name|data type|details|
|-----------|---------|-------|
|id | Integer | not null, primary key|
|route_id | Integer | not null, foreign key, indexed|
|start_waypoint_id | Integer | not null, foreign key, indexed|
|end_waypoint_id | Integer | not null, foreign key, indexed|
|workout_id | Integer | not null, foreign key, indexed|
|created_at | Datetime | not null|
|updated_at | Datetime | not null|

* index on route_id, unique: true
* index on start_waypoint_id, unique: true
* index on end_waypoint_id, unique: true
* index on workout_id, unique: true

* Belongs_to: route
* Has_one: start_wp
* Has_one: end_wp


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
|route_id | Integer | not null, foreign key, indexed|
|liker_id | Integer | not null, foreign key, indexed|
|created_at | Datetime | not null|
|updated_at | Datetime | not null|

* index on route_id, unique: true
* index on liker_id, unique: true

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
|primary_key | Integer | not null, primary key|
|route_id | Integer | not null, foreign key, indexed|
|segment_id | Integer | not null, foreign key, indexed|
|created_at | Datetime | not null|
|updated_at | Datetime | not null|

* index on route_id, unique: true
* index on segment_id, unique: true