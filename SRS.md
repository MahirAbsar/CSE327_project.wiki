# **Software Requirements Specification**

For

# **Food Wagon**

**Prepared by:**

Md. Mahir Absar Bin Mohsin (ID: 1812777042)

Md. Nahid Akhter (ID: 1721922042)

Jannatul Ferdaous (ID: 1731733042)

Riaz Rahman Rafi (ID: 1620590642)

March 11th, 2021


# Introduction

**Purpose**

The purpose of Software Requirements Specification (SRS) is to specify the description and specification for our web application &quot;Food Wagon&quot;. This document will clearly point out what we want to do with our project, how the client will interact with the system and how the admin will interact with it, also other developers will have a clear idea about our project when they go through this SRS and we can modify it later on.

**Document Conventions**

**Main Title:** Font: Times, Face: Bold, Size 18

**Sub Section Title:** Font: Times, Face: Bold, Size 14

**Other Explanations:** Font: Calibri, Face: Normal, Size: 12

**Intended Audience and Reading Suggestions**

The intended audiences are Clients, Developers and Project Manager who will evaluate this project. Keeping readability in mind, we have not used any technical terms in this SRS of our project so that everybody can understand it properly. In addition, we have made this system a single vendor system for simplicities sake. For proper understanding, a reader should start sequentially as mentioned on the table of contents.

  
 **Product Scope**

The purpose of this web application is to make it easier for people to order food specially, during this pandemic period. Also our objective is to make the user interface accessible to every age of people so that even an old person can easily get what he or she wants if that person has access to internet. Most of the current similar type application do not offer that much flexibility.


**Risk Definition**

The web application has some restrictions in its usability. A customer cannot add a product to their wish-list, they have to add the product directly to the cart. Customers can only search a product by its name, not by its rating. Finally, if the price of a product changes after a customer buys it, then the system will not generate any alert signal for the customer.


**References**

1. &quot;Django documentation | Django documentation | Django.&quot; https://docs.djangoproject.com/en/3.1/ (accessed Mar. 10, 2021).

2. M. O. contributors Jacob Thornton, and Bootstrap, &quot;Introduction.&quot; https://getbootstrap.com/docs/4.0/getting-started/introduction/ (accessed Mar. 10, 2021).

3. &quot;MySQL : MySQL Documentation.&quot; https://dev.mysql.com/doc/ (accessed Mar. 10, 2021).

# **2. Overall description**

**2.1 User Classes and Characteristics**

**User classes--**

The user classes are as follows-

1.**Customer**

The customer will be able to view, rate, ask questions and buy the products. Thus the name, id, product review, items purchased, login information and other details should be present for placement of the orders.

2. **Items**

Each item will have a type, price, title, rating, etc. that will allow the customer to help choose the item.

3. **Shopping cart**

The items that the customers ordered along their cumulative price including tax is present in the shopping cart.

4. **Payment**

The details of each payment method is needed ensuring smooth transaction. For example, if the customer chooses to pay via card, then the credit card number, customer details, the bank details will be needed.

5. **Order** 

The order details such as the order number, the details of customer associated with the order, the product details of the ordered item, etc. is needed for buying the items.

6. **Admin**

The admin can update, maintain the website and view customer&#39;s details. In order to manage the website properly the admin&#39;s personal information such as id, password and email will be required.

**User Characteristics**

The user is required to have an internet access and have basic understanding about browsing through websites.

**2.2 User Needs**

Our application is built for customers who want to browse thorough different items of our websites and purchase them without visiting the shop physically. The customers are able to search for items, add items to the cart and rate the items that they bought. For the ease of customers there is a FAQ section where the customer can drop questions and also view the previously answered questions regarding some common queries. Likewise, an admin panel is present which can only be accessed by the admins. The admin is able to accept or reject customer requests and also make changes to the website. The admin is also allowed to view customer&#39;s personal information but they aren&#39;t allowed to change that information.

**2.3 Operating Environment**

The user is required to have a system that supports a web browser as our application is web based.

**2.4 Constraints**

The constraints are as follows-

- Our application is web-based that is no mobile app is developed for this system.
- The customer needs to first login in order to buy goods from our online shopping system
- Our system doesn&#39;t have a voice search command for the use

**2.5 Assumptions**

It is assumed that the people who will be using our application will have a good knowledge of English, and have an electronic device that will support a web browser like Chrome, Opera, Mozilla Firefox, etc. The user is also required to have an internet connection to access our application.

# **3. Requirements**

**3.1 Functional Requirements**

**User Stories**

1. **Register**

As a customer I want a register feature so that I can log into the system.

**Confirmation**

- Valid user logged in and redirected to login page
- If registration is failed

- Display &quot;Email format not right&quot;
- Password and confirm password don&#39;t match

- If the user is already registered

- Use another user name

2. **Login**

As a customer, I want a login feature so that I can order items from the site

**Confirmation**

- Valid user logged in, redirect him to homepage

- &quot;Remember me&quot; ticked- ensures automatic login next time
- &quot;Remember me&quot; not ticked- forces user to login next time
- &quot;Forgot password&quot; ticked- save the new password

- Failure

- Display &quot;Incorrect user name try again&quot;, if user name is incorrect
- Display &quot;Incorrect password try again&quot;, if password is incorrect
- Display &quot;Did you register yet? Register here&quot;, if user is not registered
- Display &quot;Service unavailable try again later&quot;, if service isn&#39;t available
- Account has expired –refer to renewal page

3. **Product add, update &amp; delete**

As an admin of the site I would want an add, update and delete feature for the product so that I can modify my website.

**Confirmation**

- Add an item to the site
- Update the product if

- It&#39;s model number changes
- It&#39;s price changes
- It runs out of stock, then display &quot;out of stock&quot; message

- Delete the product if validity expires

4. **Searching**

As a customer I want a searching feature, so that I can gather information about the user easily,

**Confirmation**

- If the product is found

- Redirect customer to the product page

- If the product is not found

- Display message not found

- If something similar to the user&#39;s desired product exists-

- Suggest the products

5. **Add to cart**

As a customer I want an add to cart feature so that I can easily order my desired products

**Confirmation**

- Add an item to the cart
- Add an item with its quantity available
- Add an item with its updated price, based on the quantity
- If the desired quantity of the product isn&#39;t available

- Display- &quot;Not available&quot;

- Remove the product if, &quot;Remove button&quot; is pressed
- Calculate the total price including tax

6. **Request Approved:**

As a customer, I want to request for anything I want. As an admin of the site, I want an admin panel to check customer&#39;s request.

**Confirmation**

Admin will have the access to log in.

Admin panel will have a look on customer&#39;s request.

Admin have an understanding of how permissions work.

Admin will decide whether they will grant the request or not.

7. **Payment:**

As a customer, I want a payment feature so that I get to know the bill, pay the bill &amp; know about the payment method.

**Confirmation**

- If the product is added to the cart

- Products bill will add on the payment section.

- If the product is not added to the cart

- Nothing is displayed

- If more products are added to the cart again

- It will add the bill on the cart again.

- Payment Method--

- Customer may pay on online money transfer system

- Customer may pay cash on delivery.

8. **Ratings**

As a user I need to know the ratings of the product so that I can trust the product.

**Confirmation**

- User can rate the product between 0 to 5 stars.
- User can see previous ratings as well.
- User can skip the rating interface if they want.

9. **Frequently Asked Questions (FAQS)**

As a user, I need a FAQ section so that I can get my desired answers regarding this platform.

**Confirmation**

- User can ask questions.
- User can answer questions as well.
- User can see previously asked questions as well.

**3.2 Non-Functional Requirements**

- **Portability:** Systemrunningononeplatformcaneasilybeconvertedtorunonanotherplatform through cross plat-form technology.

- **Reliability:** The ability of the system to behave consistently in a user-acceptable manner when operating within the environment for which the system was intended.

- **Availability:** The system should be available at all times, meaning the user can access it using a web browser, only restricted by the down time of the server on which the system runs.

- **Maintainability:** A database is used for maintaining the database and the application server takes care of the site.

- **Security:** Secure access of confidential data (customer information).

- **User friendly:** System should be easily used by the customer.

- **Performance:** Performance should be fast.

- **Efficient:** System should be efficient that it won&#39;t get hang if heavy traffic or order is placed.

- **Safety:** Data in the database of system should not loss or damage.

- **Privacy:** Personal data of this system should not disclose to anyone.

#  **Appendices**

**Glossary:**

| **Term** | **Definition** |
| --- | --- |
| Admin | System administration who is given specific permission for managing and controlling the system |
| User | A customer visiting the page |
| Wish | A desirable level of achievement |
| User | Someone who can access the internet |