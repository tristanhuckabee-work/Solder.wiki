![solder_schema_basic](https://user-images.githubusercontent.com/87467157/167473555-f24d71cb-bd0e-4f10-afcf-f1bdd52e434b.PNG)

[See Schema Here](https://dbdiagram.io/d/627714bb7f945876b6d529e4)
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

<!--- # Stretch Goals
![solder schema](https://user-images.githubusercontent.com/87467157/167432027-e7b544be-d7ce-411c-b5f2-ad3f2f4a90b9.PNG)
## Wishlist
| column    | datatype  | details      |
|-----------|-----------|--------------|
| id        | int       | pk, not null |
| owner     | int       | not null     |
| createdAt | timestamp | not null     |
| updatedAt | timestamp | not null     |
- Wishlist.owner references User.id
## ItemsInWishlist
| column     | datatype  | details      |
|------------|-----------|--------------|
| id         | int       | pk, not null |
| wishlistId | int       | not null     |
| itemId     | int       | not null     |
| createdAt  | timestamp | not null     |
| updatedAt  | timestamp | not null     |
- ItemsInWishlist.wishlistId references Wishlist.id
- ItemsInWishlist.itemId references Item.id
## Favorite
| column    | datatype  | details      |
|-----------|-----------|--------------|
| id        | int       | pk, not null |
| userId    | int       | not null     |
| itemId    | int       | not null     |
| createdAt | timestamp | not null     |
| updatedAt | timestamp | not null     |
- Favorite.userId references User.id
- Favorite.itemId references Item.id --->