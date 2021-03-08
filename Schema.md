# Postgres Database Schema

## users
|column name|data type|details|
|-----------|---------|-------|
|id|Integer| not null, primary key|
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

* has_many: workouts
* has_many: followers
* has_many: followed_users
* has_many: liked_routes
* has_many: routes_liked

## workouts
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

* belongs_to: user
* has_one: route
* has_many: likes
* has_many: followers

## routes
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

* belongs_to: Workout
* has_many: segments
* has_many: likes
* has_many: comments

## segments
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

* belongs_to: route
* has_one: start_wp
* has_one: end_wp


## waypoints
|column name|data type|details|
|-----------|---------|-------|
|id | Integer | not null, primary key|
|latitude | Decimal | not null, :precision=>10, :scale=>6|
|longitude | Decimal | not null :precision=>10, :scale=>6|
|created_at | Datetime | not null|
|updated_at | Datetime | not null|

* belongs_to: segment

## likes
|column name|data type|details|
|-----------|---------|-------|
|id | Integer | not null, primary key|
|route_id | Integer | not null, foreign key, indexed|
|liker_id | Integer | not null, foreign key, indexed|
|created_at | Datetime | not null|
|updated_at | Datetime | not null|

* index on route_id, unique: true
* index on liker_id, unique: true

* belongs_to: route
* belongs_to: liker

## Comments
|column name|data type|details|
|-----------|---------|-------|
|primary_key | Integer | not null, primary key|
|route_id | Integer | not null, foreign key, indexed|
|commenter_id | Integer | not null, foreign key, indexed|
|body | String | not null|
|created_at | Datetime | not null|
|updated_at | Datetime | not null|

* belongs_to: route
* belongs_to: commenter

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