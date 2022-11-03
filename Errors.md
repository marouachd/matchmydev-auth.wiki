# What's an error 
An error is an act or condition of ignorant or imprudent deviation from a code of behavior, it can be something done or written by accident that is not correct, not accurate, or does not give the right result.

####  Example of the errors a user might meet while using our application:

## 401: UNAUTHORIZED

HTTP response status code 401 Unauthorized indicates that the request was not made because valid credentials for the targeted resource are missing.
It appear once user input existing collaborator identifier and email, and compliant password.

## 403: FORBIDEN

Is the error which means the page or resource client were trying to reach is absolutely banned.
It appear once user input matching collaborator identifier and email, and compliant password when he is already signed up.

## 404: NOT FOUND

Is the most commonly seen in client side. The server serve by displaying a 404-html page when its server does not find anything on the desired location.

It appear when user mistypes the URL OR when user input unmatching collaborator identifier and email, and compliant password or not.

## 500: 

The 500 error, with its Internal Server Error message, indicates an internal server error in the http communication protocol. The Web server then encounters a difficulty in finding a Web page, without being able to precisely identify the source of the problem.

# How we will going to handle errors 

For each of the errors we will proceed the same way : 
Once an error is identified a page will appear to explain wich error is occured and display the appropriate message.

* . 401 :  "No profile found with given identifier and/or email."
* . 403 :  "You already have signed-up with given identifier and email."
* . 404 :  "No profile found with given identifier and/or email." // "Page Not found"
* . 500 : " " 



