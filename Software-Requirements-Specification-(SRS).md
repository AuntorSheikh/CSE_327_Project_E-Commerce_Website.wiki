                                                             **  1. Introduction**

### **1.1	Purpose:**

This is a proposal for the development of an e-commerce website where users can buy their daily necessary products. Products are arranged category-wise. So, users can see their product’s pictures and buy products having their own profile by being registered. They can add favorite products to their wish list. This document contains high requirements, product vision and user stories, phase-wise development outline, and expectations.

### **1.2	Intended Audience:**

•	Visitor

•	Admin

•	All User

•	Developers

### **1.3	Intended Use:**

An e-commerce website is a virtual store where people may come in, choose their favorite items, and become customers by purchasing them. Intended uses of e-commerce websites are:

•	Sell 24/7: Like our physical store, there will be no customers returning in case the shop is closed. Customers can order at any time.

•	Convenient Shopping Experience: Provide the best shopping experience for our customers. Offer services like in-store pickup, online orders, and 
        online purchases, enabling all the payment modes that seem convenient to our shoppers.

•	Strengthens Customer-Seller Bond: With services like online chat options, telephone, and email, we can connect better with our customers.

•	Brand Building: Sharing our own story, creating a bond with each customer, upgrading our services can build our brand.

### **1.4	Product Scope:**

•	Secure registration and profile management facilities for customers.

•	Adequate searching mechanisms for easy and quick access to particular products and services.

•	Creating a shopping cart so that customers can shop ‘n’ no. of items and checkout finally with the entire shopping carts. Customers can add or 
        delete items in the cart.

•	Regular updates to registered customers of the OFS about the new arrival.

•	Uploading ‘Most purchased’ Items in each category of products in the shop.

•	Maintaining a database of regular customers of different needs.

•	Feedback mechanisms, so that customers can give their feedback for the product or service when they have purchased. Also facility rating of 
        individual products by relevant customers.

•	Adequate payment mechanism and gateway for all popular credit cards and other relevant payment options, as available from time to time.

### **1.5	Risk Definitions:**

No one can buy products during site crash or maintenance time. Another significant risk while developing an e-commerce site is the protection of our intellectual property. IP is a legal term and mostly includes our logos, taglines, content, and other copyright-related stuff. Any violation of these can cost us massive amounts of money.

                                                              **2. Overall Description**

The project is to develop a custom website where products can be sold online. This project should be user-friendly, quick to learn, and reliable software. It should run on both UNIX and Windows-based platforms.

### **2.1	User Classes and Characteristics:**

•	The user should be familiar with the shopping mall-related terminology like shopping cart/Checking out/Transaction etc.

•	The user should be familiar with the Internet.

### **2.2	User Needs:**

The main purpose of this project is to reduce manual work. A Customer can browse through the shops and choose products to place in a virtual shopping cart. The shopping cart details can be viewed and items can be removed from the cart. To proceed with the purchase, the customer is prompted to log in. Also, the customer can modify personal profile information (such as phone number and shipping address) stored by the application. The customer can also view the status of any previous orders, and cancel any order that has not been shipped yet.

### **2.3	Operating Environment:**

The product will be operating in a windows environment. The system is a website and shall operate in all famous browsers, for a model we are talking Microsoft Internet Explorer, Google Chrome, and Mozilla Firefox. Also, it will be compatible with IE 6.0. Most of the features will be compatible with the Mozilla Firefox and Opera 7.0 or higher version. The only requirement to use this online product would be an internet connection. The hardware configuration includes Hard Disk: 40GB, Monitor: 15-inch Color monitor, Keyboard: 122 keys. The basic input devices required are keyboard, mouse, and output devices are monitor, etc.

### **2.4	Constraints:**

An online store is a virtual store on the Internet where customers can browse the catalog and select products of interest. The selected items may be collected in a shopping cart. At checkout time, the items in the shopping cart will be presented as an order. At that time, more information will be needed to complete the transaction. Usually, the customer will be asked to fill or select a billing address, a shipping address, a shipping option, and payment information such as a credit card number. An e-mail notification is sent to the customer as soon as the order is placed.

### **2.5	Assumptions:**

The assumptions are:-

•	The coding should be error-free. 

•	The system should be user-friendly so that it is easy to use for the users. 

•	The system should have more capacity and provide fast access to the database.

•	The system should provide a search facility and support quick transactions. 

•	The system is running twenty-four hours a day.

•	Users may access from any computer that has internet browsing capabilities and an internet connection.

•	User must have their correct usernames and passwords to enter into their online accounts and do actions.

                                                              **3. Requirements**

### **3.1	Functional Requirements:**

### **User Story:**

1.	As a user, I need to authenticate myself so that I can see my account details, buy items and check past orders.
2.	As a user, I want to see product pictures so that I can confirm the product which I want. 
3.	As a user, I want to search for products by name, category. So that I am likely to find what I am looking for.
4.	As a user, I want to delete my cart so that I can delete the product which I don’t want. 
5.	As a user, I want to add my favorite products and delete the wish list so that I can purchase for them later and can delete them after purchasing 
        the product or if do not want the product.  
6.	As a user about to make a purchase online, I need to be able to submit my credit card details or others gateway and get authorization so that I 
        can complete my checkout. 
7.	As a user, I want to communicate with the administrator for any query that needs to build a live chatbot system.
8.	As a user, I want to rate the product so that others will know.


### User Story (Authentication):
Confirmation:

Success: Users can sign up/login/sign out.

A. Input data fields are successfully done then proceed to the next criteria login.

a. Password data field specifications - At least 7 characters, 1 number, 1 uppercase letter, 1 lowercase letter, and one special character.

b. If entries in 'Password' and 'Re-enter Password' do match and the user hits Submit, show “Successfully sign up”.

B. valid user logged in and refer to home page

a. “Remember me” ticked – store cookie/automatic login next time.

b. “Remember me” not ticked – force login next time.

C. Only logged-in users can be signed out.

Failure - display the message:

A. Error alert should be shown if the user clicks on Submit with any of the fields left blank “cannot be empty".

B. User should be prompted if username entered already exists in the system - error message “Username taken - please enter another username"

C. If entries in 'Password' and 'Re-enter Password' do not match and the user hits Submit, show error alert 'Password entries do not match'

D. If User login failed Show

a. “Email address in the wrong format”

b. “Incorrect user name, please try again”

c. “Incorrect password, please try again”

d. “Service unavailable – please try again later”

e. “Account has expired – refer to account renewal page”

E. If the user is not logged in and submit sign out button then show “Not logged in”


### User Story (Product Search):

Confirmation:

Success: Anyone can search product. The search query uses the name and description fields. If anyone searches an item using the name and description then item details will be shown.

Failure: If anyone does not searches item using the name and description then item details will not be shown – error message “Item not found".

### User Story (Add to Cart):

Confirmation:

Success: Users can Add to Cart the product.

A. Display- “This item successfully added to cart”

B. Can see the total price and quantity of the products added.

C. Allows them to purchase items, purchasing takes the user to payment form at /payments User can see the number of products has been selected.

D. User can see the product lists he/she added.

E. “New item(s) have been added to your cart”

F. “Go to cart - checkout”

Failure: Display the message.

A. “This item cannot be added to the cart. It is out of stock. “

B. “Please select another item. Continue Shopping with another item”

C. “Service unavailable – please try again later”

### User Story (Payment):

Confirmation:

Success: Users can do Payment successfully.

A. Required data are successfully given and the next step is open for payment.

B. Display- “Select Payment Method”

C. Display- “Collect your Prepayment Voucher & Enjoy Extra Savings on Selected Cards”

D. Display - “Card names (DBBL, NEXUS, bKash, Rocket)”

E. “Total amount & order summary”

F. “Payment is successfully done”

Failure - display the message:

A. “Your Account number is not valid”

B. “Please put a valid Account Number”

C. “Please input the right value of your card!”

### User Story ( Product Details)

Confirmation:

Success: The user can see product details.

A. Display- " Picture of the product"

B. Display- " Price of the product"

C. Display- "Description of the product"

D. Display - "Compare product"

E. Display- "Previous rating"

F. Display- " Discount Product"

Failure - Display Message:

A. Can't see details about retailers.

B. Can't add product details.

### User Story (Wish List):

Confirmation:

Success: Users can add the product to the wish list.

A. Display- “This item successfully added to Wish list”

B. Can see the product details.

C. Allows them to purchase items, purchasing take the user to payment format /payments User can see the number of products has been selected.

D. User can see the product lists he/she added.

E. “New item(s) have been added to your wish list”


Failure: Display the message:

“This item cannot be added to the wish list. Please select an item.“

### User Story (Live Chat):

Confirmation:

Success: Users can do live chat.

A. Display- “Show chat icon”.

B. Do chat.

C. Message sent.

D. Remove message.

Failure: Display the message:

A. Message not sent.

B. Send again.

C. Network error.

### User Story ( Review)

Confirmation:

Success: The user can give a review of the product.

A. The person who buys our product can give a review.

B. Display-" Rate the review"

C. Display- "Comment here"

D. Multipletime reviews

Failure - Display the message:

A. Those who do not buy the product will not be able to review

B. Won't be able to edit comment

C. Won't be able to delete




### **Hardware Interfaces:**

•	512 MB of ram. 

•	Dual-core processor or higher. 



### **Software Interfaces:**

•	XAMPP 

•	Sublime editors

•	MySQL server

### **3.2	Non Functional Requirements:**

### **Performance Requirements: **

There is no performance requirement in this system because the server request and response is depended on the end-user internet connection.

### **Safety Requirements:**

The database may get crushed at any certain time due to a virus or operating system failure. Therefore it is required to take the database backup so that the database is not lost. Proper UPS/ Inverter facility should be there in case of power supply failure.

### **Security Requirements:**

1.	The system will use a secured database. 
2.	Normal users can just read information but they cannot edit or modify anything except their personal and some other information. 
3.	The system will have different types of users and every user has access constraints.
4.	Software Quality Attributes
5.	There may be multiple administrators creating the project, all of them will have the right to create changes to the system. But the members or 
        other users cannot do changes. 
6.	The project should be open source. 
7.	The quality of the database is maintained in such a way so that it can be very user-friendly to all the users of the database. 
8.       The user is able to easily download and install the system.

