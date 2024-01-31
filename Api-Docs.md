## API Documentation

## USER AUTH

### All endpoints that require authentication

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET 
  * URL: /user
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "admin": null,
      }
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST 
  * URL: /login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "admin": null,
        "token": ""
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Email is required",
        "Password is required"
      ]
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "admin": null,
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "token": ""
      }
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": [
        "User with that email already exists"
      ]
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Invalid email",
        "First Name is required",
        "Last Name is required"
      ]
    }
    ```

## PRODUCTS

### Get all products.

Returns all the products.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /products
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Products": [
        {
          "id": 2,
          "name": "Sweater",
          "colors": ["blue-red-yellow-orange-white-black"],
          "size": ["x-small", "small", "medium", "large"],
          "description": "Sizes larger than xl will vary in price.",
          "price": 15.99,
          "ProductImages": [
           {
            "id": 1,
            "productId": 1,
            "img_url": "https://cdnp.sanmar.com/medias/sys_master/images/images/hbc/h92/10234018922526/9671-Crunchberry-1- 
            1717CrunchberryModelFront-337W.jpg",
            "description": "Basic shirt made of cotton. Soft-washed, garment-dyed fabric.",
            "color": "pink"
           }
          ]
        }
       ]
     }
    ```
### Get a single product.

Returns a single product by product id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /products/:productId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Products": [
        {
          "id": 2,
          "name": "Sweater",
          "colors": "blue-red-yellow-orange-white-black",
          "size": ["x-small", "small", "medium", "large"],
          "description": "Sizes larger than xl will vary in price.",
          "price": 15.99,
          "ProductImages": [
           {
            "productId": 1,
            "img_url": "https://cdnp.sanmar.com/medias/sys_master/images/images/hbc/h92/10234018922526/9671-Crunchberry-1- 
            1717CrunchberryModelFront-337W.jpg",
            "description": "Basic shirt made of cotton. Soft-washed, garment-dyed fabric.",
            "color": "pink"
           }
          ]
        }
       ]
     }
    ```

* Error response: Couldn't find a product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Product

Creates and returns a new product.

* Require Authentication: true (only admin)
* Request
  * Method: POST
  * URL: /products
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Sweater",
      "colors": "blue-red-yellow-orange-white-black",
      "size": ["x-small", "small", "medium", "large"],
      "description": "Sizes larger than xl will vary in price.",
      "price": 15.99
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "Sweater",
      "colors": "blue-red-yellow-orange-white-black",
      "size": ["x-small", "small", "medium", "large"],
      "description": "Sizes larger than xl will vary in price.",
      "price": 15.99,
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Name is required",
        "Color is required",
        "Size is required",
        "Description is required",
        "Price is required"
      ]
    }
    ```

### Edit a Product

Updates and returns an existing product.

* Require Authentication: true (only admin)
* Require proper authorization: Product must be handled by admin.
* Request
  * Method: PUT
  * URL: /products/:productId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Sweater",
      "colors": "blue-red-yellow-orange-white-black",
      "size": ["x-small", "small", "medium", "large"],
      "description": "Sizes larger than xl will vary in price.",
      "price": 15.99
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "Sweater",
      "colors": "blue-red-yellow-orange-white-black",
      "size": ["x-small", "small", "medium", "large"],
      "description": "Sizes larger than xl will vary in price.",
      "price": 15.99,
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Name is required",
        "Color is required",
        "Size is required",
        "Description is required",
        "Price is required"
      ]
    }
    ```

* Error response: Couldn't find product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Product

Deletes an existing product.

* Require Authentication: true (only admin)
* Require proper authorization: Product must be handle by admin.
* Request
  * Method: DELETE
  * URL: /products/:productId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find product with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

## PRODUCT IMAGES

### Get all Product Images

Returns all Product Images.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /product-images
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "productId": 1,
      "img_url": "https://cdnp.sanmar.com/medias/sys_master/images/images/hbc/h92/10234018922526/9671-Crunchberry-1- 
       1717CrunchberryModelFront-337W.jpg",
      "description": "Basic shirt made of cotton. Soft-washed, garment-dyed fabric.",
      "color": "pink"
    }
    ```

* Error response: Couldn't find a Product Image
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product Image couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Product Image

Create and return a new ProductImage specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /product-images
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "productId": 1,
      "img_url": "https://cdnp.sanmar.com/medias/sys_master/images/images/hbc/h92/10234018922526/9671-Crunchberry-1- 
       1717CrunchberryModelFront-337W.jpg",
      "description": "Basic shirt made of cotton. Soft-washed, garment-dyed fabric.",
      "color": "pink"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "productId": 1,
      "img_url": "https://cdnp.sanmar.com/medias/sys_master/images/images/hbc/h92/10234018922526/9671-Crunchberry-1- 
       1717CrunchberryModelFront-337W.jpg",
      "description": "Basic shirt made of cotton. Soft-washed, garment-dyed fabric.",
      "color": "pink"
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Product id is required",
        "Image url is required",
        "Description is required",
        "Color is required"
      ]
    }
    ```

* Error response: Couldn't find a Product with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found",
      "statusCode": 404
    }
    ```

### Edit a Product Image

Update and return an existing Product Image.

* Require Authentication: true
* Require proper authorization: Product Image must be handle by admin.
* Request
  * Method: PUT
  * URL: /product-images/:productImageId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "productId": 1,
      "img_url": "https://cdnp.sanmar.com/medias/sys_master/images/images/hbc/h92/10234018922526/9671-Crunchberry-1- 
       1717CrunchberryModelFront-337W.jpg",
      "description": "Basic shirt made of cotton. Soft-washed, garment-dyed fabric.",
      "color": "pink"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "productId": 1,
      "img_url": "https://cdnp.sanmar.com/medias/sys_master/images/images/hbc/h92/10234018922526/9671-Crunchberry-1- 
       1717CrunchberryModelFront-337W.jpg",
      "description": "Basic shirt made of cotton. Soft-washed, garment-dyed fabric.",
      "color": "pink"
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": [
        "Product id is required",
        "Image url is required",
        "Description is required",
        "Color is required"
      ]
    }
    ```

### Delete a Product Image

Deletes an existing product image.

* Require Authentication: true (only admin)
* Require proper authorization: Product must be handle by admin.
* Request
  * Method: DELETE
  * URL: /product-images/:productImageId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find product image with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product Image couldn't be found",
      "statusCode": 404
    }
    ```

## DESIGNS

### Get all designs.

Returns all the designs.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /designs
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Designs": [
        {
          "id": 1,
          "design_url": "https://www.uberprints.com/assets/images/templates/cat/boxing.png",
          "text_layers": 2,
          "design_price": 1.00
        }
     ]
    }
    ```
### Get a single design.

Returns a single design by design id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /designs/:designId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Designs": [
        {
          "id": 1,
          "design_url": "https://www.uberprints.com/assets/images/templates/cat/boxing.png",
          "text_layers": 2,
          "design_price": 1.00
        }
     ]
    }
    ```

* Error response: Couldn't find a design with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Design couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Design

Creates and returns a new design.

* Require Authentication: true (only admin)
* Request
  * Method: POST
  * URL: /designs
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "design_url": "https://www.uberprints.com/assets/images/templates/cat/boxing.png",
      "text_layers": 2,
      "design_price": 1.00
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "design_url": "https://www.uberprints.com/assets/images/templates/cat/boxing.png",
      "text_layers": 2,
      "design_price": 1.00
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Design url is required",
        "Text layer is required",
        "Design Price is required",
      ]
    }
    ```

### Edit a Design

Updates and returns an existing design.

* Require Authentication: true (only admin)
* Require proper authorization: Design must be handled by admin.
* Request
  * Method: PUT
  * URL: /designs/:designId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "design_url": "https://www.uberprints.com/assets/images/templates/cat/boxing.png",
      "text_layers": 2,
      "design_price": 1.00,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "design_url": "https://www.uberprints.com/assets/images/templates/cat/boxing.png",
      "text_layers": 2,
      "design_price": 1.00,
      "tag": ""
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Design url is required",
        "Text layer is required",
        "Design Price is required",
      ]
    }
    ```

* Error response: Couldn't find design with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Design couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Design

Deletes an existing design.

* Require Authentication: true (only admin)
* Require proper authorization: Product must be handle by admin.
* Request
  * Method: DELETE
  * URL: /designs/:designsId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find design with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Design couldn't be found",
      "statusCode": 404
    }
    ```

## USER DESIGNS

### Get all User designs.

Returns all the designs the user created.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /user-designs
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "UserDesigns": [
        {
          "id": 4,
          "img_url": "https://i.pinimg.com/474x/a1/7e/23/a17e23192907c8bfed8d6cb6923107e0.jpg",
          "userid": 5
        }
      ]
    }
    ```
### Get a single user design.

Returns a single user design by id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /user-designs/:userDesignId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "UserDesigns": [
        {
          "id": 4,
          "img_url": "https://i.pinimg.com/474x/a1/7e/23/a17e23192907c8bfed8d6cb6923107e0.jpg",
          "userid": 5
        }
      ]
    }
    ```

* Error response: Couldn't find a user design with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User Design couldn't be found",
      "statusCode": 404
    }
    ```

### Create a User Design

Creates and returns a new user design.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /user-designs
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "img_url": "https://i.pinimg.com/474x/a1/7e/23/a17e23192907c8bfed8d6cb6923107e0.jpg",
      "userid": 5
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "img_url": "https://i.pinimg.com/474x/a1/7e/23/a17e23192907c8bfed8d6cb6923107e0.jpg",
      "userid": 5
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Design url is required",
      ]
    }
    ```

### Edit a User Design

Updates and returns an existing design.

* Require Authentication: true 
* Require proper authorization: User must be owner of the design
* Request
  * Method: PUT
  * URL: /user-designs/:userDesignId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "img_url": "https://i.pinimg.com/474x/a1/7e/23/a17e23192907c8bfed8d6cb6923107e0.jpg",
      "userid": 5
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "img_url": "https://i.pinimg.com/474x/a1/7e/23/a17e23192907c8bfed8d6cb6923107e0.jpg",
      "userid": 5
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Design url is required",
      ]
    }
    ```

* Error response: Couldn't find user design with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Design couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a User Design

Deletes an existing user design.

* Require Authentication: true
* Require proper authorization: User must be owner of design.
* Request
  * Method: DELETE
  * URL: /user-designs/:userDesignsId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find design with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Design couldn't be found",
      "statusCode": 404
    }
    ```

## BATCHES

### Get all batches.

Returns all the batches the user created.

* Require Authentication: true (admin only)
* Request
  * Method: GET
  * URL: /batch
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Batches": [
        {
          "id": 1,
          "productId": 1,
          "xs": 5,
          "s":5,
          "m": 5,
          "designId": 3
        }
      ]
    }
    ```
### Get a single batch.

Returns a single batch by id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /batch/:batchId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Batches": [
        {
          "id": 1,
          "productId": 1,
          "xs": 5,
          "s":5,
          "m": 5,
          "designId": 3
          "Cart": {
           
          },
          "Product": {
            "size": [
            "small",
            "medium",
            "large",
            "x-large",
            "2x-large",
            "3x-large"
             ],
            "id": 1,
            "name": "Heavy-T",
            "description": "Sizes larger than xl will vary in price.",
            "price": 9.99,
          },
          "Design": {
            "id": 3,
            "design_url": "https://allutestbucket.s3.amazonaws.com/aventura_3.png",
            "text_layers": 1,
            "design_price": 0.5
          },
          "UserDesign": { null },
        }
      ]
    }
    ```

* Error response: Couldn't find a batch with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Batch couldn't be found",
      "statusCode": 404
    }
    ```

### Create a Batch

Creates and returns a new batch.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /batch
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "productId": 1,
      "xs": 5,
      "s":5,
      "m": 5,
      "designId": 3
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "productId": 1,
      "xs": 5,
      "s":5,
      "m": 5,
      "designId": 3,
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Product id is required",

      ]
    }
    ```

### Edit a Batch

Updates and returns an existing batch.

* Require Authentication: true 
* Require proper authorization: User must be owner of the batch
* Request
  * Method: PUT
  * URL: /batch/:batchId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "productId": 1,
      "xs": 5,
      "s":5,
      "m": 5,
      "designId": 3,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "productId": 1,
      "xs": 5,
      "s":5,
      "m": 5,
      "designId": 3,
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "Product id is required",
      ]
    }
    ```

* Error response: Couldn't find batch with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Batch couldn't be found",
      "statusCode": 404
    }
    ```

### Delete a Batch

Deletes an existing batch.

* Require Authentication: true
* Require proper authorization: User must be owner of batch.
* Request
  * Method: DELETE
  * URL: /batch/:batchId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find batch with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Batch couldn't be found",
      "statusCode": 404
    }
    ```

## ORDERS

### Get all orders.

Returns all the orders the user created.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /orders
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Orders": [
       {
        "id": 1,
        "userId": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "johndoe@email.com",
        "phone": 1234567890,
        "address": "123 Fargo Street",
        "special_request": "I am a little lost on designs, so I picked one from your selection.",
        "quote": 1.5,
        "workforce_race": 0,
        "processed": 1,
        "createdAt": "2024-01-31 08:31:37",
        "updatedAt": "2024-01-31 08:31:37",
        "Batches.id": 1,
        "Batches.productId": 1,
        "Batches.orderId": 1,
        "Batches.cartId": 1,
        "Batches.xs": 5,
        "Batches.s": 5,
        "Batches.m": 5,
        "Batches.l": null,
        "Batches.xl": null,
        "Batches.xxl": null,
        "Batches.xxxl": null,
        "Batches.xxxxl": null,
        "Batches.xxxxxl": null,
        "Batches.designId": 3,
        "Batches.userDesignId": null,
        "Batches.note": "All tshirts have this design",
        "Batches.createdAt": "2024-01-31 08:31:37",
        "Batches.updatedAt": "2024-01-31 08:31:37",
        "Batches.DesignId": 3,
        "Batches.Design.id": 3,
        "Batches.Design.design_url": "https://allutestbucket.s3.amazonaws.com/aventura_3.png",
        "Batches.Design.text_layers": 1,
        "Batches.Design.design_price": 0.5,
        "Batches.Product.id": 1,
        "Batches.Product.name": "Heavy-T",
        "Batches.Product.size": "[\"small\",\"medium\",\"large\",\"x-large\",\"2x-large\",\"3x-large\"]",
        "Batches.Product.description": "Sizes larger than xl will vary in price.",
        "Batches.Product.price": 9.99,
        "Batches.Product.createdAt": "2024-01-31 08:31:37",
        "Batches.Product.updatedAt": "2024-01-31 08:31:37"
        },
      ]
    }
    ```
### Get user orders.

Returns user orders by id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /orders/:orderId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Orders": [
        {
        "id": 1,
        "userId": 1,
        "firstName": "John",
        "lastName": "Doe",
        "email": "johndoe@email.com",
        "phone": 1234567890,
        "address": "123 Fargo Street",
        "special_request": "I am a little lost on designs, so I picked one from your selection.",
        "quote": 1.5,
        "workforce_race": 0,
        "processed": 1,
        "createdAt": "2024-01-31 08:31:37",
        "updatedAt": "2024-01-31 08:31:37",
        "Batches.id": 1,
        "Batches.productId": 1,
        "Batches.orderId": 1,
        "Batches.cartId": 1,
        "Batches.xs": 5,
        "Batches.s": 5,
        "Batches.m": 5,
        "Batches.l": null,
        "Batches.xl": null,
        "Batches.xxl": null,
        "Batches.xxxl": null,
        "Batches.xxxxl": null,
        "Batches.xxxxxl": null,
        "Batches.designId": 3,
        "Batches.userDesignId": null,
        "Batches.note": "All tshirts have this design",
        "Batches.createdAt": "2024-01-31 08:31:37",
        "Batches.updatedAt": "2024-01-31 08:31:37",
        "Batches.DesignId": 3,
        "Batches.Design.id": 3,
        "Batches.Design.design_url": "https://allutestbucket.s3.amazonaws.com/aventura_3.png",
        "Batches.Design.text_layers": 1,
        "Batches.Design.design_price": 0.5,
        "Batches.Product.id": 1,
        "Batches.Product.name": "Heavy-T",
        "Batches.Product.size": "[\"small\",\"medium\",\"large\",\"x-large\",\"2x-large\",\"3x-large\"]",
        "Batches.Product.description": "Sizes larger than xl will vary in price.",
        "Batches.Product.price": 9.99,
        "Batches.Product.createdAt": "2024-01-31 08:31:37",
        "Batches.Product.updatedAt": "2024-01-31 08:31:37"
        },
      ]
    }
    ```

* Error response: Couldn't find an order with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Order couldn't be found",
      "statusCode": 404
    }
    ```

### Create an Order

Creates and returns a new order.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /orders
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "userId": 2,
      "address": "123 Fargo Street",
      "products": [{
         "id": 1,
         "productId": 1,
         "xs": 5,
         "s":5,
         "m": 5,
         "designId": 3,
       }],
       "special_request": "I am a little lost on designs, so I picked one from your selection.",
       "quote": 1.50,
       "workforce_race": false,
       "processed": true,
      }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 2,
      "address": "123 Fargo Street",
      "products": [{
         "id": 1,
         "productId": 1,
         "xs": 5,
         "s":5,
         "m": 5,
         "designId": 3,
       }],
       "special_request": "I am a little lost on designs, so I picked one from your selection.",
       "quote": 1.50,
       "workforce_race": false,
       "processed": true,
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "User id is required",
        "Products is required",
        "Quote is required",
        "Workforce race is required",
        "Processed is required",
      ]
    }
    ```

### Edit an Order

Updates and returns an existing order.

* Require Authentication: true 
* Require proper authorization: User must be owner of the order
* Request
  * Method: PUT
  * URL: /orders/:orderId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "userId": 2,
      "address": "123 Fargo Street",
      "products": [{
         "id": 1,
         "productId": 1,
         "xs": 5,
         "s":5,
         "m": 5,
         "designId": 3,
       }],
       "special_request": "I am a little lost on designs, so I picked one from your selection.",
       "quote": 1.50,
       "workforce_race": false,
       "processed": true,
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 2,
      "address": "123 Fargo Street",
      "products": [{
         "id": 1,
         "productId": 1,
         "xs": 5,
         "s":5,
         "m": 5,
         "designId": 3,
       }],
       "special_request": "I am a little lost on designs, so I picked one from your selection.",
       "quote": 1.50,
       "workforce_race": false,
       "processed": true,
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-20 10:06:40"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": [
        "User id is required",
        "Products is required",
        "Quote is required",
        "Workforce race is required",
        "Processed is required",
      ]
    }
    ```

* Error response: Couldn't find order with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Order couldn't be found",
      "statusCode": 404
    }
    ```

### Delete an Order

Deletes an existing order.

* Require Authentication: true
* Require proper authorization: User must be owner of order.
* Request
  * Method: DELETE
  * URL: /orders/:orderId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find order with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Order couldn't be found",
      "statusCode": 404
    }
    ```