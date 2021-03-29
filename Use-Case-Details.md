> ### 1. **Use case title** - Register

 **Actor** - User

 **Scenario** -  

    i) Input user first name and last name

    ii) Input user ID

    iii) Enter a valid email address

    iv) Enter a password that consists of both letters and numbers

    v) Confirm your password

    vi) Click on the &quot;sign up&quot; option

    vii) Save user information on the database

 **Exception** - 

    i) No connection

    ii) Required page not found
 **Pre-condition** - 

    i) You must have the URL of the website
 **Post-condition** - 

    **Successful** -  System displays &quot;Sign up successful&quot; and redirects the user to the homepage of the website

    **Unsuccessful** - i) System displays that &quot;email format is incorrect&quot;

                      ii) System displays &quot;Password is already taken, try something new&quot;

                      iii) System displays &quot;Password doesn&#39;t match the given constraints&quot;

                      iv) System displays &quot;Password &amp; the confirmed password doesn&#39;t match&quot;

    **Exception** - Stay in the same page


> ## 2. **Use case title** - Login

 **Actor** - User/Admin

**Scenario** - 

    i) Input user ID

    ii) Input user&#39;s password

    iii) Check user ID and password to see if the user is valid

    iv) Save the ID

    v) Save the password if user clicks &quot;remember me&quot;

    vi) If the user clicks on forgot password

    vii) System asks the user to input new password and save the new password

**Exception** - 

    i) No connection

    ii) Required page not found

**Pre-condition** - 

    i) You must have the URL of the website

**Post-condition** - 

    **Successful**- Redirect the user to the homepage of the website

    **Unsuccessful**- 

                    i) System displays &quot;User ID is incorrect!! Please enter the ID again&quot;

                    ii) System displays &quot;Password is wrong!! Enter the password again&quot;

    **Exception** - Stay in the same page

> ## 3. **Use case title** - Create,Read,Update or Delete Product

**Actor** - Admin

**Scenario** - 

    i) Add a unique product ID to the database

    ii) Add product price, product image, product rating, product description and product quantity

    iii) If required delete the product by running a database query

    iv) Update the product&#39;s attributes by running a database query if needed

    v) Save the changes on the database

    vi) Write a database query to fetch the product information

**Exception** - 

    i) No database connection

    ii) Required page not found

 **Pre-condition** - 

    i) You must have the URL of the website and must have access to the database

**Post-condition** - 

    **Successful** - Display the product on the webpage

    **Unsuccessful** -  Product isn&#39;t displayed in the webpage

    **Exception** - 

                   i) Stay on the same page

                   ii) Database connection is lost

> ## 4. **Use Case title** - Searching

**Actor** - Customer/User

**Scenario** - 

    i) Enter the Name of the product on the search bar.

    ii) Click the suggested name that comes up which matches with the typed name or the model.

    iii) Whenever use focuses on the search bar, his search history will be shown

**Exception** - 

    i) Lost Connection with the database

    ii) Required Page not found

**Pre-Condition** - 

    i) Search bar is available in all the pages except the &quot;Billing Info&quot; page.

**Post-Condition** - 

    **Success**- Go to that products page if the item is found

    **Unsuccessful** – &quot;No Item Found&quot; will be shown

    **Exception** - 
                    i)Stay in the same page
                    ii)Display,"No connection"

> ## 5. **Use Case title** - Add to Cart

**Actor** - Customer/User

**Scenario** - 

    i) Add the product if &quot;Add&quot; button is clicked.

    ii) &quot;You sure you want to Add it&quot; prompt will be displayed.

    iii) Remove the product if &quot;X&quot; button is clicked.

    iv) Change the quantity of the product.

    v) Progress to the payment age if &quot;Confirm&quot; button is Pressed

    vi) Save the information in the database.

**Exception:** 

    i) Lost connection with the system.

    ii) Required URL not found.

 **Pre-Condition** - 

    i) User must be logged into the system.

    ii) User should be on &quot;user name&#39;s Cart&quot; page.

 **Post-Condition** - 

    **Success** – go to the payment page.

    **Failure** – stay in the &quot;product info&quot; page showing,

                  i) &quot;product ran out of stock&quot;,

                  Or,

                  Stay in the &quot;user name&#39;s cart&quot; page showing

                  i) &quot;product quantity exceeded&quot;



> ## 6. **Use Case Name** - Request Approved

**Actor** - Admin

**Scenario** - 

    i) User will enter the &quot;Request Approved&quot; bar by clicking it.

    ii) Whenever admin login, they will see all the requests given by the customers.

    iii) Whenever admin decide these few sorts of requests are valid, then they will approve those.

    iv) Whenever admin decide these few sorts of requests are invalid, then they will reject those.

**Exception** - 

                i) Lost Connection with the database

                ii) Requested topics are not found

**Pre-Condition** - 

                    i) Option is always open for an user.

**Post-Condition** - 

                    **Success**- If the request gets approval.

                    **Failure** –  If the request gets rejection.
 

> ## 7. **Use Case Name** : Payment

**Actor** - Customer/User

 **Scenario** - 

    i) Add the product if &quot;Add&quot; button is clicked.

    ii) Remove the product if &quot;Remove&quot; button is clicked.

    iii) Change the quantity of the product.

    iv) Progress to the payment age if &quot;Confirm&quot; button is Pressed.

    v) Customer have an option whether they will pay it by money transfer system

    Or, by cash on delivery.

    vi) Save the information in the database.

**Exception** - 

    i) Lost connection with the system.

    ii) Required URL not found.

**Pre-Condition** - 

    i) User must be logged into the system.

    ii) User should be on &quot;Payment&quot; page.

**Post-Condition** - 

    **Success**– go to the payment page.

    **Failure** – 

    stay in the &quot;product info&quot; page showing,

    &quot;product ran out of stock&quot;

