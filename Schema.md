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

## item_listing
| column Name | data type | details          |
|-------------|-----------|------------------|
| `id`         | int       | not null, primary key |
| `sneaker_id`  | int       | not null, foreign key |
| `price`       | int       | not null         |
| `size`        | float     | not null         |
| `created_at`   | datetime       | not null     |
| `updated_at`   | datetime       | not null     |

## shopping_Cart
| column name | data type | details                       |
|-------------|-----------|-------------------------------|
| `id`          | int       | not null, primary key |
| `status`  | string        | not null              |
| `user_id`     | int       | not null, foreign key         |
| `created_at`   | datetime       | not null     |
| `updated_at`   | datetime       | not null     |

## cart_items
| column name | data type | details                       |
|-------------|-----------|-------------------------------|
| `id`          | int       | not null, primary key |
| `cart_id`  | int       | not null, foreign key         |
| `item_id`     | int          | not null, foreign key         |
| `created_at`   | datetime       | not null     |
| `updated_at`   | datetime       | not null     |

## follower
| column name | Data type | details                       |
|-------------|-----------|-------------------------------|
| `id`          | int       | not null, primary key |
| `follower_id` | int       | not null, foreign key         |
| `sneaker_id`  | int       | not null, foreign key         |
| `created_at`  | datetime       | not null     |
| `updated_at`   | datetime       | not null     |