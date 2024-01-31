## Redux Store Shape

```js
Store =  {
  Session: {isAuth: Boolean, user: {userData}},

  Cart: {
    {CartData}
},

  Products: {
//Use Listings slice when on search or landing page
	allProducts: {
       [productId]: {
         productData,
   }, 
//Might not need singleProduct
      singleProduct: {
      productId: {
        {productData}
      },
  optionalOrderedList: [],
  },

  },
	
  Orders: {
//Use product slice when on product page
allOrders: {
      [orderId]: {
        orderData,
                 }
      optionalOrderedList: [],
    },
//Use user slice when/if looking at logged-in user reviews
  		User: {
            [reviewId]: {
 			reviewData,
			User: {
			  userData,
		     },
			Product: {
                 productData,
               },
               ReviewImages: [imagesData]
              },
			optionalOrderedList: [],
  },
},
  
```