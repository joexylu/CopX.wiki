# Database Schema

## Users
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | int       | not null, primary key |
| email           | str       | not null, unique      |
| username        | str       | not null, unique      |
| password_digest | str       | not null              |
| session_token   | str       | not null, unique      |

## Sneakers
| Column name  | data type | details          |
|--------------|-----------|------------------|
| id           | int       | not null, unique |
| name         | str       | not null, unique |
| ticker       | str       | not null, unique |
| style        | str       | not null, unique |
| colorway     | str       | not null         |
| retail_price | int       | not null         |
| release_date | date      | not null         |
| brand        | str       | not null         |
| description  | str       |                  |

## Item_listing
| Column Name | data type | details          |
|-------------|-----------|------------------|
| id          | int       | not null, unique |
| sneaker_id  | int       | not null, unique |
| price       | int       | not null         |
| size        | float     | not null         |

## Shopping_Cart
| Column name | data type | details                       |
|-------------|-----------|-------------------------------|
| id          | int       | not null, unique, primary key |
| sneaker_id  | int       | not null                      |
| user_id     |           | not null                      |

## Follower
| Column name | Data type | details                       |
|-------------|-----------|-------------------------------|
| id          | int       | not null, unique, primary key |
| follower_id | int       | not null                      |
| sneaker_id  | int       | not null                      |