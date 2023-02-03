## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### U1-All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### U2-All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### U3-Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/auth/
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "name": "Superman",
      "email": "john.smith@gmail.com",
      "city": "Houston",
      "state": "Texas",
      "zipcode": "30392",
    }
    ```

### U4-Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session NEW /api/auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "password"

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
      "name": "John",
      "email": "john.smith@gmail.com",
      "city": "Houston",
      "state": "Texas",
      "zipcode": "30392",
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
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### U5-Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL:/api/auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "John",
      "email": "john.smith@gmail.com",
      "city": "Houston",
      "state": "Texas",
      "zipcode": "77033",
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
      "name": "John",
      "email": "john.smith@gmail.com",
      "city": "Houston",
      "state": "Texas",
      "zipcode": "77033",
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
      "errors": {
        "email": "User with that email already exists"
      }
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
      "errors": {
        "email": "Invalid email",
        "name": "Name is required",
      }
    }
    ```

### U6: Log out

Logs out a current user with valid credentials and returns the current user's
information.

* Require Authentication: true
* Request
  * Method: GET
  * URL:  /api/auth/logout
  * Body: none

* Successful Response
  * None

## PRODUCTS

### PR1-Get all products - DONE

Returns all the products.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products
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
            "id": 1
            "title": "Arts",
            "category": "Arts",
            "creator": {
                "email": "kirin@aa.io",
                "id": 1,
                "username": "Kirin",
                "city": "Houston",
                "state": "Texas",
                "zipcode": "77033",
            },
            "createrId": 1,
            "about": "very good",
            "description": "A Make 100 Product by GEMS."
            "price": "5000.00",
            "discount": "0.8",
            "inventory": "80",
            "imageUrl": "https://link.img",
            "style": "Modern",
            "color": "Black",
            "dimension": "10x12x23",
        },
      ]
    }
    ```

### PR2-Get all Products owned by the Current User - DONE

Returns all the Products owned (created) by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/products/current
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
            "id": 1
            "title": "Arts",
            "category": "Arts",
            "creator": {
                "email": "kirin@aa.io",
                "id": 1,
                "username": "Kirin",
                "city": "Houston",
                "state": "Texas",
                "zipcode": "77033",
            },
            "createrId": 1,
            "about": "very good",
            "description": "A Make 100 Product by GEMS."
            "price": "5000.00",
            "discount": "0.8",
            "inventory": "80",
            "imageUrl": "https://link.img",
            "style": "Modern",
            "color": "Black",
            "dimension": "10x12x23",
        },
      ]
    }
    ```

### PR3-Get details of a project from an id  - DONE

Returns the details of a project specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/products/:projectId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
        {
            "id": 1
            "title": "Arts",
            "category": "Arts",
            "creator": {
                "email": "kirin@aa.io",
                "id": 1,
                "username": "Kirin",
                "city": "Houston",
                "state": "Texas",
                "zipcode": "77033",
            },
            "createrId": 1,
            "about": "very good",
            "description": "A Make 100 Product by GEMS."
            "price": "5000.00",
            "discount": "0.8",
            "inventory": "80",
            "imageUrl": "https://link.img",
            "style": "Modern",
            "color": "Black",
            "dimension": "10x12x23",
        }
    ```

* Error response: Couldn't find a project with the specified id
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

### PR4-Create a Product  - // need to add end date validations like booking feature

Creates and returns a new project.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/products
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
            "title":"newProduct04",
            "category":"production",
            "about": "very good",
            "description": "A Make 100 Product by GEMS."
            "price": "5000.00",
            "discount": "0.8",
            "inventory": "80",
            "imageUrl": "https://link.img",
            "style": "Modern",
            "color": "Black",
            "dimension": "10x12x23",
   }

    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json

      {
            "id": 1
            "title": "Arts",
            "category": "Arts",
            "creator": {
                "email": "kirin@aa.io",
                "id": 1,
                "username": "Kirin",
                "city": "Houston",
                "state": "Texas",
                "zipcode": "77033",
            },
            "createrId": 1,
            "about": "very good",
            "description": "A Make 100 Product by GEMS."
            "price": "5000.00",
            "discount": "0.8",
            "inventory": "0.8",
            "imageUrl": "https://link.img",
            "style": "Modern",
            "color": "Black",
            "dimension": "10x12x23",
     }

    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
    "errors": [
            "title : This field is required.",
            "category : This field is required.",
            "about": "This field is required.",
            "description": "This field is required.."
            "price": "This field is required.",
            "discount": "This field is required.",
            "inventory": "This field is required.",
            "imageUrl": "This field is required.",
            "style": "This field is required.",
            "color": "This field is required.",
            "dimension": "This field is required.",
    ],
    "message": "Validation Error",
    "statusCode": 400
    }
    ```


### PR5-Edit a Product

Updates and returns an existing product.

* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
  * Method: PUT
  * URL: /api/products/:productId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
            "title":"newProduct04",
            "category":"production",
            "about": "very good",
            "description": "A Make 100 Product by GEMS."
            "price": "5000.00",
            "discount": "0.8",
            "inventory": "80",
            "imageUrl": "https://link.img",
            "style": "Modern",
            "color": "Black",
            "dimension": "10x12x23",
       }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
            "id": 1
            "title": "Arts",
            "category": "Arts",
            "creator": {
                "email": "kirin@aa.io",
                "id": 1,
                "username": "Kirin",
                "city": "Houston",
                "state": "Texas",
                "zipcode": "77033",
            },
            "createrId": 1,
            "about": "very good",
            "description": "A Make 100 Product by GEMS."
            "price": "5000.00",
            "discount": "0.8",
            "inventory": "80",
            "imageUrl": "https://link.img",
            "style": "Modern",
            "color": "Black",
            "dimension": "10x12x23",
    }

    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "errors": [
            "title : This field is required.",
            "category : This field is required.",
            "about": "This field is required.",
            "description": "This field is required.."
            "price": "This field is required.",
            "discount": "This field is required.",
            "inventory": "This field is required.",
            "imageUrl": "This field is required.",
            "style": "This field is required.",
            "color": "This field is required.",
            "dimension": "This field is required.",
        ],
        "message": "Validation Error",
        "statusCode": 400
    }
    ```

* Error response: Couldn't find a project with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": [
          "Product couldn't be found"
      ],
      "message": "HTTP Error",
      "statusCode": 404
    }
    ```

### PR6 - Delete a Product

Deletes an existing project.

* Require Authentication: true
* Require proper authorization: Product must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/products/:productId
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
## Cartitems

###  PL1: Get all cartitems for all users 

Returns all the cartitems.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/cartitems
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Cartitems": [
            {
                  "Product": {
                             "title":"newProduct04",
                             "category":"production",
                             "about": "very good",
                             "description": "A Make 100 Product by GEMS."
                             "price": "5000.00",
                             "discount": "0.8",
                             "inventory": "80",
                              "imageUrl": "https://link.img",
                              "style": "Modern",
                              "color": "Black",
                               "dimension": "10x12x23",
                  },
                   "User": {
                                   "id": 1,
                                   "name": "Superman",
                                   "email": "john.smith@gmail.com",
                                   "city": "Houston",
                                   "state": "Texas",
                                   "zipcode": "30392",
                                }

                  "userId": 1,
                  "id": 1,
                  "productId": 1,
                  "quantity": 1,
              }
          ]
      }
    ```
### PL2: Get all cartitems owned by the Current User for all their products

Returns all the cartitems owned (created) by the current user.
* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/cartitems/current
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    "Cartitems": [
        {
                  "Product": {
                             "title":"newProduct04",
                             "category":"production",
                             "about": "very good",
                             "description": "A Make 100 Product by GEMS."
                             "price": "5000.00",
                             "discount": "0.8",
                             "inventory": "80",
                              "imageUrl": "https://link.img",
                              "style": "Modern",
                              "color": "Black",
                               "dimension": "10x12x23",
                  },
                   "User": {
                                   "id": 1,
                                   "name": "Superman",
                                   "email": "john.smith@gmail.com",
                                   "city": "Houston",
                                   "state": "Texas",
                                   "zipcode": "30392",
                                }

                  "userId": 1,
                  "id": 1,
                  "productId": 1,
                  "quantity": 1,
        }
    ]
    ```
### PL3: Get all cartitems associated with a Product (lower priority)
Returns all the cartitems owned (created) by the current user.
* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/products/:projectId/cartitems
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "Cartitems": [
        {
                  "Product": {
                             "title":"newProduct04",
                             "category":"production",
                             "about": "very good",
                             "description": "A Make 100 Product by GEMS."
                             "price": "5000.00",
                             "discount": "0.8",
                             "inventory": "80",
                              "imageUrl": "https://link.img",
                              "style": "Modern",
                              "color": "Black",
                               "dimension": "10x12x23",
                  },
                   "User": {
                                   "id": 1,
                                   "name": "Superman",
                                   "email": "john.smith@gmail.com",
                                   "city": "Houston",
                                   "state": "Texas",
                                   "zipcode": "30392",
                                }

                  "userId": 1,
                  "id": 1,
                  "productId": 1,
                  "quantity": 1,
        }
      ]
    }
### PL4: Get details of a cartitem from an id (will need for edit page)
Returns the details of a Cartitem specified by its id.
* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/cartitems/:cartitemId
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
                  "Product": {
                             "title":"newProduct04",
                             "category":"production",
                             "about": "very good",
                             "description": "A Make 100 Product by GEMS."
                             "price": "5000.00",
                             "discount": "0.8",
                             "inventory": "80",
                              "imageUrl": "https://link.img",
                              "style": "Modern",
                              "color": "Black",
                               "dimension": "10x12x23",
                  },
                   "User": {
                                   "id": 1,
                                   "name": "Superman",
                                   "email": "john.smith@gmail.com",
                                   "city": "Houston",
                                   "state": "Texas",
                                   "zipcode": "30392",
                                }

                  "userId": 1,
                  "id": 1,
                  "productId": 1
                  "quantity": 1,
    }
    ```
* Error response: Couldn't find a Cartitem with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
 ```json
      {
      "message": "Cartitem couldn't be found",
      "statusCode": 404
      }
  ```
### PL5: Create a cartitem for a Cartitem based on the Cartitem’s Id (required)
Creates and returns a new Cartitem for a Cartitem based on the specified Id..
* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/products/:productId/cartitems
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
          {
            "quantity":1
           }
    ```
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
                  "Product": {
                             "title":"newProduct04",
                             "category":"production",
                             "about": "very good",
                             "description": "A Make 100 Product by GEMS."
                             "price": "5000.00",
                             "discount": "0.8",
                             "inventory": "80",
                              "imageUrl": "https://link.img",
                              "style": "Modern",
                              "color": "Black",
                               "dimension": "10x12x23",
                  },
                   "User": {
                                   "id": 1,
                                   "name": "Superman",
                                   "email": "john.smith@gmail.com",
                                   "city": "Houston",
                                   "state": "Texas",
                                   "zipcode": "30392",
                                }

                  "userId": 1,
                  "id": 1,
                  "productId": 1,
                  "quantity": 1,
    }
    ```
*Error response: Couldn't find a Cartitem with the specified id
  *Status Code: 404
  *Headers:
    *Content-Type: application/json
  *Body:
  ```json
        {
        "message": "Cartitem couldn't be found",
        "statusCode": 404
      }
  ```
*Error response: Only one user can back one project
  *Status Code: 404
  *Headers:
    *Content-Type: application/json
  *Body:
  ```json
  {
   "message": "Validation Error",
   "statusCode": 400
  }
  ```
### PL6: Edit a cartitem (required)
Updates and returns an existing Cartitem.
* Require Authentication: true
* Require proper authorization: Cartitem must belong to the current user
* The only part that changes is the Cartitem Id
* Request
  * Method: PUT
  * URL: /api/cartitems/:cartitemId
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
         {
                  "Product": {
                             "title":"newProduct04",
                             "category":"production",
                             "about": "very good",
                             "description": "A Make 100 Product by GEMS."
                             "price": "5000.00",
                             "discount": "0.8",
                             "inventory": "80",
                              "imageUrl": "https://link.img",
                              "style": "Modern",
                              "color": "Black",
                               "dimension": "10x12x23",
                  },
                   "User": {
                                   "id": 1,
                                   "name": "Superman",
                                   "email": "john.smith@gmail.com",
                                   "city": "Houston",
                                   "state": "Texas",
                                   "zipcode": "30392",
                                }

                  "userId": 1,
                  "id": 1,
                  "productId": 1,
                  "quantity": 1,
        }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
      {
                  "Product": {
                             "title":"newProduct04",
                             "category":"production",
                             "about": "very good",
                             "description": "A Make 100 Product by GEMS."
                             "price": "5000.00",
                             "discount": "0.8",
                             "inventory": "80",
                              "imageUrl": "https://link.img",
                              "style": "Modern",
                              "color": "Black",
                               "dimension": "10x12x23",
                  },
                   "User": {
                                   "id": 1,
                                   "name": "Superman",
                                   "email": "john.smith@gmail.com",
                                   "city": "Houston",
                                   "state": "Texas",
                                   "zipcode": "30392",
                                }

                  "userId": 1,
                  "id": 1,
                  "productId": 1,
                  "quantity": 1,
      }
    ```
* Error Response: Cartitem Id did not exist
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Cartitem couldn't be found ",
      "statusCode": 404
    }
    ```
* Error response: Cartitem does not belong to current user
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:
      ```json
      {
      "errors": [
        "The cartitem is not belongs to the current user"
       ],
      "message": "Forbidden Error",
      "statusCode": 403
      }
    ```
* Error response: Couldn't find a Cartitem with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Cartitem couldn't be found",
      "statusCode": 404
    }
    ```
### PL7: Delete a cartitem (required)
Deletes an existing Cartitem.
* Require Authentication: true
* Require proper authorization: Cartitem must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/cartitems/:cartitemId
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
* Error response: Couldn't find a Cartitem with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Cartitem couldn't be found",
      "statusCode": 404
    }
    ```
