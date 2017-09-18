# Sample State

```javascript
{
  products: {
    1: {
      id: 1,
      title: "Black T-Shirt",
      price: 30,
      description: "100% cotton, made in U.S.A.",
      seller_id: 5,
      comment_ids: [3, 4]
    }
    2: {
      id: 2,
      title: "Grey T-Shirt",
      price: 30,
      description: "100% cotton, made in U.S.A.",
      seller_id: 5,
      comment_ids: []
    }
  }
  comments: {
    3: {
      id: 3,
      body: "Cool Shirt!",
      user_id: 3,
      product_id: 1
    }
    4: {
      id: 4,
      body: "Awesome!",
      user_id: 12,
      product_id: 1
    }
  }
  session: {
    currentUser: {
      id: 12,
      username: "brainzilla",
    }
  }
}```
