## Redux Store Shape

```js
Store =  {
  Session: {isAuth: Boolean, user: {userData}},

  Carts: {CartData}

  Products: {
	allProducts: [productId]: {productData},
        //Might not need singleProduct
        singleProduct: {productData}
  },
  Orders: {
         allOrders: {[orderId]: {orderData}},
         singleOrder: {orderData}
  		
  },
  Designs: {
     isLoaded: Boolean, 
     allDesigns: [designId]: {designData}, 
     userDesigns: null, 
  },
  Batches: {isLoaded: Boolean, allBatches: {}, singleBatch: {}}
  
```