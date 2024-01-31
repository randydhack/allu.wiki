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
   allOrders: {
      [orderId]: {orderData}
      optionalOrderedList: [],
    },
   singleOrder: {orderData}
  		
},
  Designs: {
      [designId]: { isLoaded: Boolean, allDesigns: {designData}, userDesigns: null},
      optionalOrderedList: [],
}
  
```