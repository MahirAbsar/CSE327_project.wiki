> ### **1. Use case title** - Register


 **Actor** - User

 **Scenario** -  

    i) Input user first name and last name

    ii) Input user ID

    iii) Enter a valid email address

    iv) Enter a password that consists of both letters and numbers

    v) Confirm your password

    vi) Click on the "sign up" option

    vii) Save user information on the database

 **Exception** - 

    i) No connection

    ii) Required page not found
 **Pre-condition** - 

    i) You must have the URL of the website
 **Post-condition** - 

    Successful -  System displays "Sign up successful" and redirects the user to the homepage of the website

    Unsuccessful - i) System displays that "email format is incorrect"

                      ii) System displays "Password is already taken, try something new"

                      iii) System displays "Password doesn't match the given constraints"

                      iv) System displays "Password and the confirmed password doesn't match"

    Exception - Stay on the same page



> ## 2. **Use case title** - Login

 **Actor** - User/Admin

**Scenario** - 

    i) Input user ID

    ii) Input user's password

    iii) Check user ID and password to see if the user is valid

    iv) Save the ID

    v) Save the password if the user clicks "remember me"

    vi) If the user clicks on forgot password

    vii) System asks the user to input new password and save the new password

**Exception** - 

    i) No connection

    ii) Required page not found

**Pre-condition** - 

    i) You must have the URL of the website

**Post-condition** - 

    Successful- Redirect the user to the homepage of the website

    Unsuccessful- 

                    i) System displays "User ID is incorrect!! Please enter the ID again"

                    ii) System displays "Password is wrong!! Enter the password again"

    Exception - Stay in the same page


> ## 3. **Use case title** - Create,Read,Update or Delete Product

**Actor** - Admin

**Scenario** - 

    i) Add a unique product ID to the database

    ii) Add product price, product image, product rating, product description and product quantity

    iii) If required delete the product by running a database query

    iv) Update the product's attributes by running a database query if needed

    v) Save the changes on the database

    vi) Write a database query to fetch the product information

**Exception** - 

    i) No database connection

    ii) Required page not found

 **Pre-condition** - 

    i) You must have the URL of the website and must have access to the database

**Post-condition** - 

    Successful - Display the product on the webpage

    Unsuccessful -  Product isn't displayed on the webpage

    Exception - 

                   i) Stay on the same page

                   ii) Database connection is lost


> ## 4. **Use Case title** - Searching

**Actor** - Customer/User

**Scenario** - 

    i) Enter the Name of the product on the search bar.

    ii) Click the suggested name that comes up which matches with the typed name or the model.

    iii) Whenever a user focuses on the search bar, his/her search history will be shown

**Exception** - 

    i) Lost Connection with the database

    ii) Required Page not found

**Pre-Condition** - 

    i) Search bar is available in all the pages except the "Billing Info" page.

**Post-Condition** - 

    Success- Go to that products page if the item is found

    Unsuccessful – "No Item Found" will be shown

    Exception - 
                    i)Stay in the same page
                    ii)Display,"No connection"


> ## 5. **Use Case title** - Add to Cart

**Actor** - Customer/User

**Scenario** - 

    i) Add the product if the "Add" button is clicked.

    ii) "You sure you want to add it", prompt will be displayed.

    iii) Remove the product if the "X" button is clicked.

    iv) Change the quantity of the product.

    v) Progress to the payment age if the "Confirm" button is Pressed

    vi) Save the information in the database.

**Exception:** 

    i) Lost connection with the system.

    ii) Required URL not found.

 **Pre-Condition** - 

    i) User must be logged into the system.

    ii) User should be on the "user name's Cart" page.

 **Post-Condition** - 

    Success – go to the payment page.

    Failure – stay in the "product info" page shows,

                  i) "product ran out of stock",

                  Or,

                  Stay in the "user name's cart" page showing

                  i) "product quantity exceeded"



> ## 6. **Use Case Name** - Request Approved

**Actor** - Admin

**Scenario** - 

    i) User will enter the "Request Approved" bar by clicking it.

    ii) Whenever admin login, they will see all the requests given by the customers.

    iii) Whenever admin decide these few sorts of requests are valid, then they will approve those.

    iv) Whenever admin decide these few sorts of requests are invalid, then they will reject those.

**Exception** - 

                i) Lost Connection with the database

                ii) Requested topics are not found

**Pre-Condition** - 

                    i) Option is always open for an user.

**Post-Condition** - 

                    Success- If the request gets approval.

                    Failure –  If the request gets rejection.
 

> ## 7. **Use Case Name** : Payment

**Actor** - Customer/User

 **Scenario** - 

    i) Add the product if the "Add" button is clicked.

    ii) Remove the product if the "Remove" button is clicked.

    iii) Change the quantity of the product.

    iv) Progress to the payment age if the "Confirm" button is Pressed.

    v) Customer have an option whether they will pay it by money transfer system

    Or, by cash on delivery.

    vi) Save the information in the database.

**Exception** - 

    i) Lost connection with the system.

    ii) Required URL not found.

**Pre-Condition** - 

    i) User must be logged into the system.

    ii) User should be on the "Payment" page.

**Post-Condition** - 

    Success– go to the payment page.

    Failure – 

    stay in the "product info" page shows,

    "product ran out of stock"

**Post-Condition** - 

    Success– go to the payment page.

    Failure – 

    stay in the "product info" page shows,

    "product ran out of stock"
**Post-Condition** - 

    Success– go to the payment page.

    Failure – 

    stay in the "product info" page shows,

    "product ran out of stock"
> ## 8. **Use Case Name** : Frequently Asked Questions
 
**Actor** - Customer/User     
  
**Scenario** - 
     1.admin can set up some question over here about the service of this certain website.
 
     2.user can find it on the homepage.

     3.user can make comment on the comment box.
**Exception** - 

    i) Lost connection with the system.

    ii) Required URL not found.
**Pre-Condition** - 

    i) User must be logged into the system.

    ii) User should be on the FAQs page.
**Post-Condition** - 

    Success– go to the FAQ page.

    Failure – 

    stay in the home page
  
> ## 9. **Use Case title** - Ratings
   
**Actor** - Customer/User 

**Scenario** - 
     1.user can go into this page by clicking on the ratings option on the home page.
 
     2.user can rate it by clicking on the stars.

     3.user can make comment on the comment box.

     4.user can comment on the comment box by clicking the post button.
 
     5.user can attach a file by clicking on the attach sign.
**Exception** - 

    i) Lost connection with the system.

    ii) Required URL not found.
**Pre-Condition** - 

    i) User must be logged into the system.

    ii) User should be on the ratings page.

**Post-Condition** - 

    Success– go to the FAQ page.

    Failure – 

    stay in the home page 


    
  



