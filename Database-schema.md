### Database link: https://dbdiagram.io/d/61fecfe285022f4ee543f1b7


## Users
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| email        | string(225)   | not null, unique      |
| username        | string(25)   | not null, unique      |
| hashedPassword | string    | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## Reviews
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| userId        | integer    | not null, foreignKey     |
| spotId        | integer    | not null, foreignKey     |
| activityId        | integer    | not null, foreignKey     |
| title | string    | not null              |
| reviews | text    | not null              |
| rating  | int    |              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## Spots
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| country | string   | not null              |
| url | string   | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## Bookings
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| spotId        | integer    | not null, foreignKey     |
| userId        | integer    | not null, foreignKey     |
| stateDate        | datetime    | not null     |
| endDate        | datetime    | not null     |
| createAt        | timestamp    | not null     |
| updateAt        | timestamp    | not null     |

## Activities 
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| spotId        | integer    | not null, foreignKey     |
| userId        | integer    | not null, foreignKey     |
| address        | string    | not null     |
| city        | string    | not null     |
| state        | string    | not null     |
| name        | string    | not null     |
| price        | decimanl    | not null     |
| description        | text    | not null     |
| guests  | int    | not null             |

## Images
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key, increment |
| activityId        | integer    | not null, foreignKey     |
| url        | varchar    | not null     |
| createdAt        | timestamp    | not null     |
| updatedAt        | timestamp    | not null     |