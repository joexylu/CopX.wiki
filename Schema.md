# Database Schema

## users
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`             | int       | not null, primary key |
| `email `         | str       | not null, unique      |
| `username`        | str       | not null, unique      |
| `password_digest` | str       | not null              |
| `session_token`   | str       | not null, unique      |
| `created_at`   | datetime       | not null     |
| `updated_at`   | datetime       | not null     |
* index on `email, unique: true`
* index on `session_token, unique: true`
* association: `has_one :shopping_Cart` , `has_many :followings`

## sneakers
| column name  | data type | details          |
|--------------|-----------|------------------|
| `id`           | int       | not null, primary key |
| `name`         | str       | not null, unique |
| `ticker`       | str       | not null, unique |
| `style`        | str       | not null, unique |
| `colorway`     | str       | not null         |
| `retail_price` | int       | not null         |
| `release_date` | date      | not null         |
| `brand`        | str       | not null         |
| `description`  | str       |                  |
| `created_at`   | datetime  | not null     |
| `updated_at`   | datetime  | not null     |
* index on `ticker, unique: true`
* associations: `has_many :item_listing`, `has_many :followers`

## item_listing
| column Name | data type | details          |
|-------------|-----------|------------------|
| `id`         | int       | not null, primary key |
| `sneaker_id`  | int       | not null, foreign key |
| `price`       | int       | not null         |
| `size`        | float     | not null         |
| `created_at`   | datetime       | not null     |
| `updated_at`   | datetime       | not null     |
* associations: `belong_to :sneakers`, `has_one :cart_item`

## shopping_Cart
| column name | data type | details                       |
|-------------|-----------|-------------------------------|
| `id`          | int       | not null, primary key |
| `status`  | string        | not null              |
| `user_id`     | int       | not null, foreign key         |
| `created_at`   | datetime       | not null     |
| `updated_at`   | datetime       | not null     |
* association: `belongs_to user`, `has_one :listing_item` through `item`

## cart_item
| column name | data type | details                       |
|-------------|-----------|-------------------------------|
| `id`          | int       | not null, primary key |
| `cart_id`  | int       | not null, foreign key         |
| `item_id`     | int          | not null, foreign key         |
| `created_at`   | datetime       | not null     |
| `updated_at`   | datetime       | not null     |
* association: `belongs_to :cart`, `belongs_to :item`

## follower
| column name | Data type | details                       |
|-------------|-----------|-------------------------------|
| `id`          | int       | not null, primary key |
| `follower_id` | int       | not null, foreign key         |
| `sneaker_id`  | int       | not null, foreign key         |
| `created_at`  | datetime       | not null     |
| `updated_at`   | datetime       | not null     |
* association: `belongs_to :user`, `belongs_to :sneaker`