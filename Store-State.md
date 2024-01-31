## Redux Store Shape

```js
Store =  {
  Session: {
     isAuth: Boolean, 
     user: {userData}
  },

  Cart: {
     allCartBatches: {cartData}
  },

  Products: {
     //Use Listings slice when on search or landing page
     allProducts: { [productId]: {productData} },
     //Might not need singleProduct
     singleProduct: {productData}
  },
  ProductImages: {
     allProductImages: {productImageData},
     singleProductImage: {produceImageData} 
  }
  Orders: {
     allOrders: { [orderId]: {orderData} },
     singleOrder: {orderData}
  		
  },
  Designs: {
     isLoaded: Boolean, 
     allDesigns: { [designId]: {designData} }, 
     userDesigns: null 
  }
  
```