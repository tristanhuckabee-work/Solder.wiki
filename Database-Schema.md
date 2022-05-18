[![new db](https://user-images.githubusercontent.com/87467157/169120707-d4a02595-ff4a-46bc-adee-838c43d3fb89.PNG)](https://dbdiagram.io/d/627714bb7f945876b6d529e4)

[See Schema Here](https://dbdiagram.io/d/627714bb7f945876b6d529e4) or Click the Image Above
## User
| column         | datatype    | details          |
|----------------|-------------|------------------|
| id             | int         | pk, not null     |
| firstName      | varchar(30) | not null         |
| lastName       | varchar(30) | not null         |
| email          | email       | unique, not null |
| hashedPassword | varchar     | not null         |
| profilePic     | varchar     |                  |
| biography      | text        |                  |
| createdAt      | timestamp   | not null         |
| updatedAt      | timestamp   | not null         |
## Item
| column      | datatype    | details      |
|-------------|-------------|--------------|
| id          | int         | pk, not null |
| sellerId    | int         | not null     |
| name        | varchar(50) | not null     |
| description | emailtext   |              |
| price       | varchar(10) | not null     |
| pics        | text        |              |
| createdAt   | timestamp   | not null     |
| updatedAt   | timestamp   | not null     |
- Item.sellerId references User.id
## Cart
| column      | datatype    | details      |
|-------------|-------------|--------------|
| id          | int         | pk, not null |
| owner       | int         | not null     |
| createdAt   | timestamp   | not null     |
| updatedAt   | timestamp   | not null     |
- Cart.owner references User.id
## ItemsInCart
| column    | datatype  | details      |
|-----------|-----------|--------------|
| id        | int       | pk, not null |
| itemId    | int       | not null     |
| cartId    | int       | not null     |
| createdAt | timestamp | not null     |
| updatedAt | timestamp | not null     |
- ItemsInCart.itemId references Item.id
- ItemsInCart.cartId references Cart.id
## Reviews
| column | datatype | details |
|--------|----------|---------|
| id | int | pk, not null |
| user_id | int | not null |
| item_id | int | not null |
| rating | int | not null |
| review | text |  |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |