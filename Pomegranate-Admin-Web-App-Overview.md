# Pomegranate Admin Web App

The Pomegranate Admin Web App allows someone to create a Business Account and manage Suppliers and Users that belong to that Business Account.

Only administrative users that belong to the Business Account can access the Admin Web App.  Non-admin users can only use the Mobile App to create and manage Orders.

This is a site for getting work done, so, while it should not be ugly, functionality and ease of use are the primary concerns.


## Landing Page

The first page of the web site, users don't have to be logged in to view this page.

The page has some self-promotion and site-wide statistics.
The page also has two buttons:
* Login - takes the user to the Login Page
* Signup - takes the user to the Signup Page


## Signup Page

The Signup Page allows new users to create a Business Account and a User Account.

The Signup Page should describe how the system works and what it costs.
The two Apps (mobile app for managing Orders and the Web app for administrative tasks).
The cost per month based on number of users and when billing will happen.
The first month free.

The page has fields to enter the Business Account:
* Business Name - must be unique, required field.
* Business Address:
    * Street address 1 - first street address, required field.
    * Street address 2 - second street address, optional field.
    * Suite number - suite or apartment number, optional field.
    * City - city part of the address, required field.
    * State - state part of the address, required field.
    * Zip Code - zip code part of the address, required field.
* Admin User Name - name of the first user who is the initial Admin user, required field.
* Admin User Email - email address of the initial Admin user, required field.
* Admin User Password - password for the initial Admin user, required field.
* Default Order Number Prefix - value to add to the beginning of an Order number for this Supplier, optional field.
* Order Details Format - how should the details of an order be formatted when sending to the Supplier, required field.  This should be a drop down of the following choices:
    * Email body - the order details will be included in the body of the email as a white-space padded table.
    * CSV attachment - the order details will be in an attachment to the email, the attachment will be a CSV (comma separated values) file.
    * Excel attachment - the order details will be in an attachment to the email, the attachment will be an Excel spreadsheet file.
* Billing information - TBD

The page has two buttons:
* Signup - submit the Business information to create a Business Account.  
    * Business information is validated.  
    * If errors are found while trying to create the Business Account, appropriate error messages will be displayed.  
    * If the Business account is successfully created, the user is taken to the Login Page.
* Cancel - returns the user to the Home Page.


## Login Page

The Login Page allows existing users to authenticate themselves so they can perform Administrative functions.

The page has the following fields:
* User Email - email address of the user that is logging in, required field.
* User Password - password of the user that is logging in, required field.

The page has two buttons:
* Login - submits the user's information for authentication.  
    * If authentication fails, the user stays on the Login Page with appropriate error messages displayed.  
    * If authentication is successful, the user is taken to the Admin Summary Page.
* Cancel - returns the user to the Home Page.


## Home Page

The Admin Summary Page displays a summary of the Business Account:
* Number of Suppliers
* Number of Users
* Number of Active Orders

The page has the following buttons:
* User Admin - takes the user to the User Admin Page
* Supplier Admin - takes the user to the Supplier Admin Page
* Logout - logs the user out, returns them to the Landing Page


## User Admin Page

The User Admin Page allows administrative users to manage the Users in the Business Account.

The page displays a paginated list of Users.

Each listed User has two buttons:
* Edit User - opens the Edit User Popup.
* Delete User - opens the Delete User Confirmation Popup.

The page has the following buttons:
* Add User - opens the Add User Popup.
* Logout - logs the user out, returns them to the Landing Page

### Add User Popup

The Add User Popup allows administrative users to enter information about a user they wish to add to the system.

The popup has the following fields:
* User Name - name of the new user who is being added, required field.
* User Email - email address of the new user who is being added, required field.
* User Role - multi-select drop down of roles to assign to the user, determines what functions they can do, required field.

The popup has two buttons:
* Save - submits the entered user information to the service for adding.
    * If there are errors while attempting the add, the administrative user will be kept on the Add User Popup and appropriate error messages will be displayed.  
    * If the new user is successfully added, the popup will close and the administrative user will be returned to the User Admin Page. Also, an email will be sent to the user's address containing a link to the Set Password Page, where the user can complete the setup of their user account.
* Cancel - closes the popup, returning the user to the User Admin Page.


### Edit User Popup

The Edit User Popup allows administrative users to update information about a user in the system.

The popup has the following fields:
* User Name - name of the user, required field.
* User Email - read only field, email address of the user.
* User Role - multi-select drop down of roles that the user has, required field.

The popup has the following buttons:
* Save - submits the user information to the service for updating, closes the popup, returning the user to the User Admin Page.
* Cancel - closes the popup, returning the user to the User Admin Page, no values are saved.
* Reset Password - sends an email to the user's address containing a link to the Set Password Page.


### Delete User Confirmation Popup

The Delete User Confirmation Popup allows administrative users to confirm delete of a user account.

The popup has the following fields:
* User Name - name of the user, read only field.
* User Email - email address of the user, read only field.
* User Role - list of roles the user currently has, read only field.

The popup has the following buttons:
* Delete - the user account is removed, the popup is closed, returning the user to the User Admin Page.
* Cancel - no user is deleted, the popup is closed, returning the user to the User Admin Page.


## Supplier Admin Page

The Supplier Admin Page allows administrative users to manage the Suppliers in the Business account.
A Supplier is someone that your Business sends Orders to.

The page displays a paginated list of Suppliers.

Each listed Supplier has two buttons:
* Edit Supplier - opens the Edit Supplier Popup.
* Delete Supplier - opens the Delete Supplier Confirmation Popup.

The page has the following buttons:
* Add Supplier - opens the Add Supplier Popup.
* Logout - logs the user out, returns them to the Landing Page

### Add Supplier Popup

The Add Supplier Popup allows administrative users to enter information about a Supplier they wish to add to the system.

The popup has the following fields:
* Supplier Name - name of the new Supplier Business that is being added, required field.
* Supplier Email - email address where Orders for this Supplier are sent, required field.
* Notes - free form text field where administrative users can put notes about the Supplier, optional field.

The popup has two buttons:
* Save - submits the entered user information to the service for adding.
    * If there are errors while attempting the add, the administrative user will be kept on the Add User Popup and appropriate error messages will be displayed.  
    * If the new user is successfully added, the popup will close and the administrative user will be returned to the User Admin Page. Also, an email will be sent to the user's address containing a link to the Set Password Page, where the user can complete the setup of their user account.
* Cancel - closes the popup, returning the user to the User Admin Page.

### Edit Supplier Popup

The Edit Supplier Popup allows administrative users to update information about a Supplier in the system.

The popup has the following fields:
* Supplier Name - name of the new user who is being edited, required field.
* Supplier Email - email address of the new user who is being edited, required field.
* Notes - free form text field where administrative users can put notes about the Supplier, optional field.

The popup has two buttons:
* Save - submits the entered Supplier information to the service for adding.
    * If there are errors while attempting the add, the administrative user will be kept on the Add Supplier Popup and appropriate error messages will be displayed.  
    * If the new Supplier is successfully added, the popup will close and the administrative user will be returned to the Supplier Admin Page. * Cancel - closes the popup, returning the user to the Supplier Admin Page.


### Delete Supplier Confirmation Popup

The Delete Supplier Confirmation Popup allows administrative users to confirm delete of a supplier.

The popup has the following fields:
* Supplier Name - name of the Supplier, read only field.
* Supplier Email - email address of the Supplier, read only field.

The popup has the following buttons:
* Delete - the Supplier is removed, the popup is closed, returning the user to the Supplier Admin Page.
* Cancel - no Supplier is deleted, the popup is closed, returning the user to the Supplier Admin Page.
