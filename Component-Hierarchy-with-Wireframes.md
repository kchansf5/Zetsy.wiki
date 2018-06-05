# **Component Hierarchy with Wireframes**

## Functional Component Hierarchy
* `Root`
  * `App`
    * `NavBar`
    * `MainPage`
    * `Footer`

## NavBar
* `NavBar`
  * Components:
    * `SessionButtonsContainer` + `SessionButtons` + `ShoppingCart`
      * State: `session`

**Note:** All other components are rendered inside of MainPage


## Homepage

* `ProductIndexContainer` + `ProductIndex`
  * Route: `/#/
  * State: `products`
  * Components
     * `ProductIndexItem`
       * State: `product[:id]`
* `SearchContainer` + `SearchComponent`

![homepage](https://github.com/kchansf5/etsy_clone/blob/master/wireframes/homepage-01.png)
![search](https://github.com/kchansf5/etsy_clone/blob/master/wireframes/search-02.png)

## Products
* `ProductIndexContainer` + `ProductIndex`
  * Route: `/#/products
  * State: `products`
  * Components
    * `ProductIndexItem`
      * State: `product[:id]`

![product_index](https://github.com/kchansf5/etsy_clone/blob/master/wireframes/product_index-03.png)

* `ProductShowContainer` + `ProductShowItem`
  * Route: `/#/products/productId`
  * State: `product[:id]`
  * Components
    * `ProductShowItemDescription`
      * State: `product[:id]`

![product_show](https://github.com/kchansf5/etsy_clone/blob/master/wireframes/product_show-04.png)

* `ReviewsIndexContainer` + `ReviewsIndex`
  * Route: `/#/products/productId`
  * State: `reviews`
  * Components
    * `ReviewIndexItem`
      * State: `product[:id]`

![reviews](https://github.com/kchansf5/etsy_clone/blob/master/wireframes/reviews-05.png)

## Session

* `SessionFormContainer` + `SessionForm`
  * Route: `/#/signin` and `/#/signup`
  * State: `errors.signin`

![signup](https://github.com/kchansf5/etsy_clone/blob/master/wireframes/signup-06.png)
![signin](https://github.com/kchansf5/etsy_clone/blob/master/wireframes/signin-07.png)

## Shopping Cart

* `ShoppingCartContainer` + `ShoppingCartForm`
  * Route: `/#/cart`
  * State: `product[:id]`
  * Components
    * `ShoppingCartIndexItem`
      * State: `product[:id]`


![cart](https://github.com/kchansf5/etsy_clone/blob/master/wireframes/cart-08.png)

