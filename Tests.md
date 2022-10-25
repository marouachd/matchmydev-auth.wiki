
# What's test?

 In a web application a test is a scenario that challenges the application with input data, expected results and obtained results!
 Basically testing is to compare obtained results to expected results. The test is successful if both results are the same.

# Why testing ?  

- To identify defects
- To reduce flaws 
- Improve product quality

# UAT : User Acceptance Test:
User Acceptance Testing is a type of testing performed by the end user or the client to verify/accept the software system before moving the software application to the production environment.
And this will be the type of test that we will apply to our interfaces to be able to confirm the quality.

# Acceptance criteria: 

Acceptance criteria (AC) are the conditions that a software product must meet to be accepted by a user, a customer, or other systems. They are unique for each user story and define the feature behavior from the end-user's perspective

**For the sign up page we will test :**

* If we will be able to access to matchmydev, redirected to sign-in and having the sucess message "Sign-up successful, you can now sign-in." when all inputs are valide. 

* If an error message "Password does not match requirements." will appear when I input matching collaborator identifier and email, and non compliant password.

* If an error message "Required field." will appear if we let required field empty.

* If an error message "No profile found with given identifier and/or email."will appear when we will try to sign up with an unvailable profile. 

* If an an error message "You already have signed-up with given identifier and email." will appear when we will try to sign up with a profile already signed up.