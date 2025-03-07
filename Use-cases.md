## Use case: User registration

****Description**:**
A new user wants to sign up for the heart health application using their email and password.

**Primary actor:**
User (a person signing up for the application).

**Goals:**
Create an account and gain access to the application.

**Stakeholders:**
User, system administrators, application developers

**Pre-conditions:**
User must have a stable internet connection, user must not have an existing account, user must have a valid email address

**Post-conditions:**
User account is successfully created and user can access the service.

**Basic Flow:**
* User navigates to the sign-up page.
* System prompts the user to enter: 
  * name 
  * email
  * password
  * password confirmation
* User submits the registration form.
* System validates the information:
  * Checks if the email is already registered.
  * Ensures the password meets security requirements.
* If valid, system creates user account (and displays a confirmation message.)
* System sends a verification email to user.
* User is directed to health information form.

**Alternative paths:**
* User enters an already registered email -> system displays an error message -> user logs in using registered email or chooses a different email.
* Weak password entered -> system prompts the user to create a stronger password -> user creates a stronger password.
* Email format invalid -> system notifies the user and requests a valid email.
