## Use case details:
## Title: Register into website.
## Actor: user.
## Scenario: 
     1.	User has to fill up registration from by entering name, phone no, e-mail, password and uploading an image.
     2.	User has to confirm his/her password.
     3.	If password and confirm password does not match user could not register in the website.

## Expectation:
     1.User input error.
## Pre-conditions:
     1.	Users have internet connection.
     2.Users can read and write English.
     3.Users have devices that support internet service.
     4.Users are familiar with web browsing and can interact with website.
## Post-conditions:
     1.	Successful: User can get the message successfully registered.
     2.	Unsuccessful: user can get the message for wrong input.
     3.	Exception: Stay in the same page if possible.

## Title: Log into website
## Actor: user.
## Scenario:
     1.	User has to fill up by entering user name, e-mail and password.

## Expectation:
     1.	User input error (wrong password and email).
## Pre-conditions:
     1.Users have internet connection.
     2.Users can read and write English.
     3.Users have devices that support internet service.
     4. User has register on the system.

## Post-conditions:
     Successful: User can get the message successfully logged in.
     Unsuccessful: user can get the message for wrong input.
     Exception: Stay in the same page if possible.


## Title: Registration for restaurant.
## Actor: Restaurant.
## Scenario: 
    1. Restaurant has to fill up registration from by entering Restaurant name, phone no, e-mail, password.
    2. Restaurant has to confirm their password.
    3.If password and confirm password does not match Restaurant could not register in the website.

## Expectation:
    1.User input error.
## Pre-conditions:
    1.Users have internet connection.
    2.Users can read and write English.
    3.Users have devices that support internet service.
    4.Users are familiar with web browsing and can interact with website.
## Post-conditions:
    Successful: User can get the message successfully registered.
    Unsuccessful: user can get the message for wrong input.
    Exception: Stay in the same page if possible.


## Title: Place an order.
## Actor: User.
## Scenario:
     1.	User has to select item from menu.
     2.	User can search item and restaurants.
     3.	After selecting food user has to fill up an order form by entering name, email, phone no, address 
     4.	Then user has to confirm order.
## Exception:
     1.	Too many server request is not controllable for the server.
     2.	Too much user at a same time can cause server traffic.
     3.	User Input error.
## Precondition:
     1.	Users can read and write English.
     2.	Users have devices that support internet service.
     3.	Users have internet connection.
     4.	Users are familiar with web browsing and can interact with website.
     5.	User has register on the system.
     6.	User have to logged into the system for order food. 
## Postcondition:
     1.	Successful: User can order food successfully.
     2.	Unsuccessful: Due to server problem user can’t order food. User can see an error message and system are asking for try again.
     3.	Exception: Stay in the same page if possible.

## Title: order confirmation.
## Actor: user.
## Scenario:
    1.	User will get a confirmation mail.
    2.User will see order (food name, price and quantity).
    3.User will also able to see total price.
## Exception:
    1.Too many server request is not controllable for the server.
    2.Too much user at a same time can cause server traffic.
## Precondition:
    1.Users can read and write English.
    2.Users have devices that support internet service.
    3.Users have internet connection.
    4.Users are familiar with web browsing and can interact with website.
    5.User has register on the system.
    6.User have to logged into the system for orderconfirmation. 
## Postcondition:
    1.	Successful: User can order food successfully.
    2.	Unsuccessful: Due to server problem user can’t order food. User can see an error message and system are asking for try again.
    3.	Exception: Stay in the same page if possible.


## Title: payment method.
## Actor: user, restaurant.
## Scenario:
     1.	User will get two method option. (a) cash and (b) online payment.
     2.	For online payment it will show paid.
## Exception:
     1.	Too many server request is not controllable for the server.
     2.	Too much user at a same time can cause server traffic.
     3.	User Input error.


















