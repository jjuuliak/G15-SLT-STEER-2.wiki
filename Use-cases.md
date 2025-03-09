A use case is a description of the ways in which a user interacts with a system or product. 

## Core system cases

### <u>Use case: User registration</u>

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


***


### <u>Use case: User logs in</u>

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

***

### <u>Use case: User logs out</u>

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

**Alternative path:**<br/>
User closes the browser without logging out -> system auto-logs out user after a set timeout for security.

<br/>

## Account management

### <u>Use case: User navigates to settings</u>
**Description:**
User accesses the settings page from the dashboard to update personal preferences, account details, or application configurations.

**Primary actor:**
User (a registered person managing their settings).

**Goals:**
Modify account information, adjust preferences, or configure system settings.

**Stakeholders:**
User, system administrators.

**Pre-conditions:**
User is logged into the application, system has a settings menu accessible from the dashboard and chat.

**Post-conditions:**
User successfully accesses the settings page, user may modify and save settings before exiting.

**Basic flow:**
* User logs into the application and lands on the dashboard.
* User clicks the Settings option from the top bar navigation menu.
* System loads the Settings Page, displaying available options such as:
  * General (email, password)
  * Profile (health data)
  * Language
  * Security Settings (two-factor authentication, device management)
  * Appearance (dark mode, font size)
* User selects a settings category and modifies preferences
* (User saves changes)
* System confirms changes and updates the application accordingly.


Alternative path:<br />
User updates settings but internet connection is lost<br />
-> user modifies settings but loses internet connectivity before saving.<br />
-> system detects the issue and displays: "Connection lost. Changes were not saved."<br />
-> user must reattempt saving once the connection is restored.

***

### <u>Use Case: User edits email in settings</u> 

**Description:**
User navigates to settings in order to update their registered email address.

**Primary actor:**
User (a registered person updating their account information).

**Goals:**
Change the email address associated with the user account.

**Stakeholders:**
User, system administrators.

**Pre-conditions:**
User is logged into the application, the new email must not be already associated with another account, user’s current view is chat or dashboard.

**Post-conditions:**
User’s email is updated in the system, system sends a verification email to the new email address, user may need to re-authenticate with the new email.

**Basic flow:**
* User logs in and navigates to Settings in the top bar from the dashboard or chat.
* User navigates to General
* System displays the account details, including the current email.
* User clicks the "Edit" button next to the email field.
* System prompts user to enter a new email and confirm the change.
* User inputs the new email and submits the request.
* System checks the new email:
  * Ensures the email format is valid.
  * Verifies that the email is not already registered.
* System sends a verification email to the new address with a confirmation link.
* User receives the email and clicks the verification link.
* System updates the email in the user’s account and logs the user out.
* User must log in again using the new email.

**Alternative paths:**<br/>
User enters an invalid email format -> system displays an error message.<br />
User tries to enter an email already in use -> system notifies the user and prompts them to enter a different email.<br />
User does not verify the new email -> system does not update the email and continues using the old one.<br />
User cancels the email change before submitting -> system keeps the existing email.