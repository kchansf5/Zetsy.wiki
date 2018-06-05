# **Etsy Clone Routes**
## **HTML**

* `GET /` StaticPagesController#root

## **Frontend Routes**

* `/home` - website homepage
* `/login`
* `/signup`
* `/users/:userId` - user profile page
* `/products` - products index page
* `/products/:productId` - product show page
* `/cart` - shopping cart 

## **API EndPoints**

## **`Users`**

* `GET /api/users/:id` - user info

* `POST /api/users/` - create user

## **`Session`**

* `POST /api/session` - log in
* `DELETE /api/session` - log out

## **`Products`**

* `GET /api/products` - all products
* `GET /api/products/:id` - individual product

## **`Shopping Cart`**

* `GET /api/shopping_cart` - shopping cart info

## **`Reviews`**

* `POST /api/products/:product_id/reviews` - create a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - delete a review

## **`Search`**

* `GET /api/search` - shows search results