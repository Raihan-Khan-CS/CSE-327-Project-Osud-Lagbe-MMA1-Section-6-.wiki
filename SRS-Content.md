# 1. Introduction 
In our country we have seen that groceries, foods are available in online but in the medicine sector it’s very difficult to find a medicine store online where we can order medicine online and get delivery without going the dispensary physically. During the pandemic of COVID-19 it’s a must needed thing where social distancing is the first priority and during the lockdown. We can go to the medical shop but it’s a risky thing. Therefore, high traffic is always an issue, also it takes more time and money to buy medicine from a physical shop.  So we think about the necessity of people and get motivated to build a web application **“Osud Lagbe”** where life will be easier for everyone. Our vision is to supply medicine to people at any time anywhere. Here, we assure that everything our customers buy is 100% authentic.

## 1.1 Purpose 
**“Osud Lagbe”** is a web-based ecommerce application where consumer can buy medicine through their online order. It is a one-stop solution where people can find various medicines including COVID-19 related medicines and other items in this online platform. Besides medicine, here you can also find other health care products like food supplements, birth control products, hair care products, skincare products, beauty products, etc. People can order their required medicines or other medical related available items from online and the delivery support will provide the products door to door for the users. Using this system user can get their needed medicine without leaving home. They can save money and they do not need to go out in this pandemic situation to buy medicine. So the online medicine delivery system is very helpful and it will act as a blessing for the people. 

## 1.2 Intended Audience 
* Developers 
* Testers 
* Project Managers
* Sales and Marketing Teams

## 1.3 Intended Use 
### Developers: 
They can use this SRS for better understanding of the project, the functionality of the project. If the project need any improvement in any part or need to add any extra features they can do it easily. 

### Testers: 
Basically they will search for the bug of the projects and tell the developers where they have to work on. SRS play a vital role for the testers, because from the SRS they will easily understand where is the bug of this project, which part the developer team should improve. 

### Project Managers: 
They will know about what is the outcome of this project, what is the scope of work of this project and what is the sustainability of this project. Overall they can get an idea about the project in a very short time by the purpose and scope of the product. 

### Sales and marketing Teams: 
From the SRS the Sales and marketing Teams can easily get an idea about what they are going to sale or promote. Also which features are available in this project, it will help them to convince their customer to grab their attention of the easy use of the solution. 

## 1.4 Product Scope 
**“Osud Lagbe”** is an online-based medicine delivery service where customers can buy medicine through their online order. By using this web-based applications user will get an online service which are easier, faster, and trustworthy. 

### Benefits
* Secure registration and profile management facilities for Customers. 
* Adequate searching mechanisms for easy and quick access to particular products and services.
* Creating a Shopping cart so that customers can shop ‘n’ no. of items and checkout finally with the entire shopping carts. Customers can add or delete items in the cart.
* Regular updates to registered customers of the OFS about new arrivals.
* Uploading ‘Most Purchased’ Items in each category of products in the Shop.
* Strategic data and graphs for Administrators about the items that are popular in each category. 
* Maintaining database of regular customers of different needs.
* Shop employees are responsible for internal affairs like processing orders, assure home delivery, getting customer's delivery-time feedback, updating order's status and answering client's queries online.
* Customers can give feedback for the product or service which they have purchased. 
* Online payment option initially through bKash and cash on delivery. 

### Objectives 
* To delivery medicine to our customers at any time. 
* Remove the hassle of our customer to come to the dispensary physically. 

### Goal 
Our goal is to provide a hassle free and trust worthy medicine delivery to our customers, where all of the products are 100% authentic. 

## 1.5 Risk Definitions 
* As it is a online medicine supply service there is a risk of illegal uses of drug. 
* We don't have any age restrictions to order medicine. 
* Nobody can use the system if they are not using internet. 
* False order can be placed. 

# 2. Overall Description
We are going to build a web-based e-commerce application.  Here we are going to provide medicine all over our country anytime, anywhere. We are going to provide all types of medicine and health care products that are authentic so people must be interested in this and feel safe to buy this. The product will support multiple target platforms (Android & Web).

In Bangladesh, there is very few online medicines service.  Many people nowadays, don’t want to go outside for buying a product. They are very much dependent on the online platform. Rather than we also think about our recent pandemic situation that people get their medicine in the home. 

This platform is for all kinds of people in our country.  we think about students, housewives, and girls customers as well. The user is simply anyone that has access to the Internet and a web browser. It is assumed that the user is familiar enough with a computer to operate the browser, keyboard, and mouse and is capable of browsing too, from, and within simple websites and we assure you that it’s easy to use.
 
## 2.1 User Classes and Characteristics 
The product will include two user classes.

### Admin: 
Admin will control all over the platform. Admin will manage customer status, product details, shopping cart store, order arrangement, payment system, delivery process, and all. Admin will also handle accounts. Admin will handle public notification as well and what should we will add to the cart and what we should delete and update. 

### Customer: 
The customer will work as a user. we will provide the customer with a user account. Customers can choose a product and can buy a product. we provide cash on delivery and bkash.

### Others: 
Anyone can view our websites. They can view our products. If they want they can contact us as we will add the contact us option and if they have any questions they can check our FAQ


We have a primary user on a regular basis. We have no secondary user. The customer and admin is the only primary user. Admin will provide his own supply. 


We will always fulfill our customer’s needs. If anyone provides his/her prescription status we will provide that. Our main service is we will active 24/7 and our service is fast

## 2.2 User Needs 

Users will have access to a dashboard that lists all of the product's functions (features). In the event of an emergency, Covid-19 patients will use this app. They can get online consultations with doctors, emergency oxygen, emergency ambulance, and emergency plasma services by using this program. They must also be aware of ways to avoid contracting the virus. They can seek a test at home for Covid-19 if they need it. Those who are experiencing symptoms can request a test via the internet. The medical team will gather their samples and return home. Doctors, hospital employees, and emergency service providers, on the other hand, will be able to contact with users using this app. In this section, tell us what you'd like to change. After that, press the button

## 2.3 Operating Environment
It is a web application so it will work when the system is connected to the internet. The User can use the application using the given ID. ID will provide, when the user registers.
 
## 2.4 Constraints 
• System is wirelessly networked with an encryption

• System is only accessible throughout the world via internet browser. 

• Database is password protected.

• Should use less RAM and processing power.

• Each user should have an individual ID and
password.

• Only the administrator can access the whole
system.

## 2.5 Assumptions  
 • Each user must have a valid user id and password 

 • Medicine must have to be available in stock to order

 • User have to login to his account or signup if it's his/her first time to add his/her desired medicines to cart 

 • Order will be confirmed only after confirming payment system confirmation.

# 3. Requirements 

## 3.1 Functional Requirements 

### Registration
If the customer wants to medicine then he/she must be registered, an unregistered user can’t go to the shopping cart. Users can create a profile by using their name, email address, phone.

### Login
Customer logins to the system by entering valid user id and password for the shopping. By using one email address or phone number, the user can create only one account.

### Changes to Cart
Changes to cart means the customer after login or registration can make an order or cancel the order of the product from the shopping cart. If the medicines are available then they can select and add these medicines to the cart. After adding medicines into the cart to confirm their order, they have to give email, phone number, and mailing address for delivering the medicine.

### Payment
In this system, we are dealing with the mode of payment by Cash On Delivery and Bkash Sent money. We will extend this to credit cards, debit cards, and SSL Gateway for mobile payment, etc. in the future.

### Logout 
After ordering medicine the customer has to log out. Users can track the medicine into the system.


### Admin
Admin can log in to the system by using Admin ID and password. Admin can see all the functions. Admin can update the medicine list. Admin also can add or modify or delete any information from the system. Admin can receive the medicine order list by one by one user.

## 3.2 Non Functional Requirements 
### Performance Requirements
* The user interface of any page will respond within 3 seconds. 
* The system will accommodate high number of products and users without any fault. 
* The system will be able to process a notification in 1 second or less. 

### Safety Requirements
We won't have to deal with security problems too much because this is an online platform. However, in order to prevent unnecessary risks and emergencies, the system would be able to warn other users who are breaking community standards and in case of emergency it will suspend the user immediately and in case of system failure automatically system data will be backed up. 

### Security Requirements 
* System will use secure database.
* Normal user is unable to modify their information except the checkout information, they just read the information. 
* System will have different type of user and every user should have access constraints. 

### Software Quality Attributes 
* Adaptability: We'll try to make it as adaptable as possible to fix problems.
* Availability: The system will remain within the database and there will be no time constraints. It will support 24/7 operations. 
* Usability: Software can be used again and again without distortion. 
* Maintainability: To improve its reusability and efficiency, the platform will be maintainable efficiently and method will be written in such way that other developer could work and maintain as per need very easily. 
* Accessibility: The admin and other users can access the system but the access level is controlled for each user according to their scope of work.  
