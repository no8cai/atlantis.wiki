# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/users` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/session` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/session` and `/users` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying projects.
      

## 

### Create a Product

* As a logged in user, I want to be able to create new product.
  * When I'm on the `/createproduct' page:
    * I can create and submit a new project to the main page:
      * So that I can have my product listed.


### Viewing Projects

* As a logged in/out user, I want to be able to view all of the most recent products posted.
  * When I'm on the `/` page:
    * I can view all of the products available to buy:
      * So that I can read and interact with all of the product listed.
      
* As a logged in/out user, I want to be able to view a single product.
  * When I'm on the `/products/:productId` page:
    * I can view the content of a single Product.
      * So that I can read the product details and interact with the review when logged in.

### Updating Products

* As a logged in user, I want to be able to edit my Product by clicking an Edit button associated with the Project.
  * When I'm on the `/editproduct/:productId`:
    * I can click "Edit" to make permanent changes to Product I have posted.
      * So that I can fix any errors I make in my Product.

### Deleting Product

* As a logged in user, I want to be able to delete my Product by clicking a Delete button associated with the Product.
  * When I'm on the `/editproduct/:productId`:
    * I can click "Delete" to permanently delete a Product I have posted.
      * So that when I realize my product may not be available I can delete my project.

## 

### Create Cart

* As a logged in user, I want to be able to put products to my cart.
  * When I'm on the `/projects/:projectId/cart` page:
    * I can add a new product to the cart:
      * So that I can order these items when I checkout.


### Viewing Cart

* As a logged in user, I want to be able to view all of the cart items.
  * When I'm on the `/profile/cart` page:
    * I can view all of the products I have put in:
      * So that I can read and interact with all of the items listed.
      

### Updating Cart

* As a logged in user, I want to be able to edit my cart by adding or removing product.
  * When I'm on the `/profile/cart`:
    * I can click "remove" to remove the item, and add item in the product page
      * So that I can go through my though about what I want to buy. 

### Deleting Cart

* As a logged in user, I want to be able empty my cart.
  * When I'm on the `/profile/cart`:
    * I can click "remove" to revmoe all the items in the cart.
      * So that I will not buy anthing.

## 

### Create Order

* As a buyer, I want to be able to create order with items in cart.
  * When I'm on the `/createorders' page:
    * I can create and submit a new order to the order page:
      * So that I can submit order for my purchase.


### Viewing Order

* As a logged in/out user, I want to be able to view all of orders I have been made.
  * When I'm on the `/profile/orders` page:
    * I can view all of the orders:
      * So that I can read all of the tiers for different orders.
      

### Updating Order

* As a logged in user, I want to be able to edit my Order by clicking an Edit button .
  * When I'm on the `/profile/orders/orderId`:
    * I can click "Edit" to make permanent changes to the order I have posted in a certain time frame.
      * So that I can edit the item I don't what in a certain time frame.

### Deleting Order

* As a logged in user, I want to be able to cancel my order.
  * When I'm on the `/profile/order`:
    * I can click "Delete" to permanently delete any Order I have made.
      * So that if I realize I don't want to purchase I can cancel the order .

