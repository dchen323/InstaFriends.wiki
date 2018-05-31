# Schema Information

## users

| column name | data type | details |
| ----------- | --------- | ------- |
|     id      |  integer  | not null, primary key|
|  username   |  string   | not null, indexed, unique |
| name | string | not null
| password_digest| string | not null |
| session_token | string | not null, unique|
| img_url| string | |
 

## pictures

| column name | data type | details |
| ----------- | --------- | ------- |
|     id      |  integer  | not null, primary key|
| author_id | integer | not null, indexed, foreign key linking to user|
| img_url | string | not null |
| caption | text | |


## likes

| column name | data type | details |
| ----------- | --------- | ------- |
|     id      |  integer  | not null, primary key|
| author_id | integer | not null, indexed, foreign key linking to user|
| picture_id | integer |not null, indexed on [:picture_id, :author_id] unique: true, foreign key linking to picture|

## comments

| column name | data type | details |
| ----------- | --------- | ------- |
|     id      |  integer  | not null, primary key|
| author_id | integer | not null, indexed, foreign key linking to user|
| picture_id | integer |not null, indexed, foreign key linking to picture|
| body | text | not null |

## follows

| column name | data type | details |
| ----------- | --------- | ------- |
|     id      |  integer  | not null, primary key|
| user_id | integer | not null, indexed, foreign key linking to current user|
| followed_id | integer | not null, indexed on [:followed_id, :user_id] unique: true, foreign key linking to user followed |

or use inverse of?



