```javascript
{
  entities: {
   products: {
     1: {
       id: 1,
       productName: "mug"
       userId: 9,
       description: "one of a kind hand-made mug",
       price: 10.00,
       imageUrl: "mug-url",
    },
     2: {
       id: 2,
       productName: "chair"
       userId: 10,
       description: "one of a kind hand-made chair",
       price: 120.00,
       imageUrl: "chair-url",
    }
   },
   images: {
     1: {
       id: 1,
       productId: 1,
       imageUrl: "mug-url"
     }
     2: {
       id: 2,
       productId: 2,
       imageUrl: "chair-url"
     }
   },
   users: {
     1: {
       id: 1,
       username: "user1"
     },
     2: {
       id: 2,
       username: "user2"
    }
   },
   shoppingCartItems: {
     5: {
        id: 5,
        productId: 15,
        quantity: 5
     },
     6: {
        id: 6,
        productId: 25,
        quantity: 3
     }
   }
   reviews: {
     16: {
       id: 9,
       userId: 2,
       productId: 8,
       rating: 4,
       comment: "pretty good product. like the color lots."
     }
     19: {
       id: 5,
       userId: 3,
       productId: 18,
       rating: 3,
       comment: "this item is just okay."
     }
   }
  },
  ui: {
    loading: true/false
  }
  errors: {
    signIn: ["Invalid username/password combination"],
    register: ["Username cannot be blank", "Password must be at least 6 characters", "Email cannot be blank"],
  },
  session: { currentUserId: 11 }
}
```