A use case is a description of the ways in which a user interacts with a system or product. 

## Use case: User registration

**Description**:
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


## Use case: User logs in

**Description:**
User accesses their account by entering their email and password to use the heart health application.

**Primary Actor:**
User (a registered person accessing their account).

**Goals:**
Gain access to the heart health application.

**Stakeholders:**
User, system administrators.

**Pre-conditions:**
User must have an existing, registered account, user’s email must be verified.

**Post-conditions:**
User is successfully logged in and redirected to the dashboard.

**Basic Flow:**
* User navigates to the Login Page.
* System prompts user to enter:
  * Email
  * Password
* User enters the information and clicks "log in" button.
* System verifies:
  * Email exists in the database.
  * Password matches the stored credentials.
* If valid, system logs user in and redirects them to the dashboard.

**Alternative paths:**
* Incorrect email or password entered -> system displays an error message.
* User forgot password -> system provides a “Forgot Password” option to reset it.


## Use case: User logs out

**Description:**
User securely logs out of their account and is redirected to the login or home page.

**Primary Actor:**
User (a logged-in person who wants to log out).

**Goals:**
End the session and prevent unauthorized access.

**Stakeholders:**
User, system administrators.

**Pre-conditions:**
User must have an account and be logged in to the application, user is in the dashboard or chat view at the beginning of the flow.

**Post-conditions:**
User is successfully logged out.

**Basic flow:**
* User navigates to the top bar.
* (User opens settings view.)
* User clicks the Logout button.
* System terminates the user session.
* System redirects user to the Login Page.

**Alternative path:**<br />
User closes the browser without logging out -> system auto-logs out user after a set timeout for security.