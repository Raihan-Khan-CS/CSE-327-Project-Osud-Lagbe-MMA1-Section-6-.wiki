# Use Case Description Osudh Lagbe
## Title : Log In
### Actor : Admin, customer
### Scenario:    
* Customers can view login page. 
* Admin can view login page. 

### Pre Condition : 
* Actors must register his/her valid user id, name, email id, password.
* Actors Must have an internet connection and device
* Customer must be in the customer list

### Post Condition : 
* If the use case was successful, the actor is now logged into the system.
* If not the system state is unchanged. Due to network work errors, users and admin are unable to log in.

### Exception: 
* If in the precondition of the actor enters an invalid name and/or password, the system displays an error message. 
* Required page not found. 
* No database connection. 

## Title : Product Update

## Title : form product

### Actor : customer

### Scenario:    
* Customers purchasing products online
* Customers can view the products then add to cart.

### Pre Condition: 
* Customers must Login/register to add product to the cart. 
* Customers Must have an stable internet connection.

### Post Condition : 
* If the login successful, the Customer  can add product to the cart.
* Due to poor network , users unable to log in.

### Exception: 
* Required page not found. 
* No database connection.

## Title : Shopping Cart Integration

### Actor : customer

### Scenario:    
* Customers Add product to cart from Products for purchasing products online.
* Customers after login can add products to cart.
* After view product customer can add specific amount of product to the cart.
* From previous order Customer can reorder.
* After adding cart Customer also can view product before checkout.

### Pre-Condition: 
*  Successfully after Login/register the Customers can add product to the cart. 
* Customers Must have a stable internet connection.

### Post Condition: 
* the Customer can add product to the cart after login
* Due to poor network , users unable to log in.

### Exception: 
* network error
* No database connection.


## Title : Product Update
### Actor : Admin
### Scenario : 

Admin can view the Admin Dashboard page.

In the admin dashboard, there will be an option name Medicine List where an admin needs to enter generic names of medicine, medicine name, power, 
quantity, and the updated price for adding a medicine successfully into the list.

Admin can modify any information regarding medicine and its details.

Admin can also delete a medicine from the list by choosing the delete medicine option from the Admin Dashboard.

Admin can update this list at any time.

### Pre Condition :

*	The admin must have an internet connection.

*	Admin must have login id and password.

*	Medicines are available in the market.

*	Medicines list is up to date regularly.

### Post Condition :

*	Successful: Successfully update about medicine to the site. Add a new medicine on the site with details or update any information such as the recent price of the product. Delete a medicine from the list.

*	Unsuccessful: Due to a network work error admin can be unable to log in.

### Exception :

*	Required page not found.

*	No database connection.

*	Stock out medicine.

*	Drug shortages in the market.


## Title : Search Product

### Title : Order System
### Actor : 
Admin, customer

### Scenario: 
To order medicine, the customer must provide his or her name, contact number, email address, and location. The customer has to choose the medicine he/she wants to order also enter the number of drugs he wishes to order.The customer need to choose how he wanted to pay. After receiving the order, the admin will verify each and every detail and check customer information is valid or not. And then when the admin confirm the order customer will buy medicine

### Pre Condition :
 
*	Actors must create an account on the system and have gadgets that can connect to the internet. 

*	Actors are accustomed to online browsing and can engage with the website.

*	To order medicine from home, the actor must be logged into the system.

### Post Condition :

*	Successful: The customer was able to order successfully.

*	Unsuccessful: Customers are unable to order due to a lack of medicine.

### Exception : 

*	The server cannot handle an excessive number of requests.

*	Server traffic can be caused by having too many users online at the same time.

*	Error in User Input.


## Title : Payment Method 
### Actor : Admin , customer
### Scenario: 
When the customer will order then the admin will show a total payment slip. After that customer will choose cash on delivery or online payment and give a delivery address. admin will verify card, id, and all. Then admin will track the order and confirm his/her payment 

### Pre Condition : 
* Actors Must log in to the website. 
* Actors must have an internet connection. 
* Customer selects medicine and add cart. 
* Medicine is in stock. 

### Post Condition: 
* If the user card is valid then he/she can pay successfully. 
* If not due to network error , log in error any types error happened it will show unsuccessful

### Exception :
* Customer card has no money. 
* The customer will show invalid information. 
* Required page not found and no database connection.

### Title : Delivery System

