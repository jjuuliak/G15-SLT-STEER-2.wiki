A use case is a description of the ways in which a user interacts with a system or product. <br/>
**Note**: as the dashboard design is not finished, some of the use cases in said category are examples.

## Navigation
* [Core system cases](#core-system-cases)
  * [Use case: User registration](#use-case-user-registration)
  * [Use case: User logs in](#use-case-user-logs-in)
  * [Use case: User logs out](#use-case-user-logs-out)
* [Account management](#account-management)
  * [Use case: User navigates to settings](#use-case-user-navigates-to-settings)
  * [Use case: User edits email in settings](#use-case-user-edits-email-in-settings)
* [Chat use cases](#chat-use-cases)
  * [Use case: User navigates to the chat page](#use-case-user-navigates-to-the-chat-page)
  * [Use case: User starts a new chat](#use-case-user-starts-a-new-chat)
  * [Use case: User revisits an old chat](#use-case-user-revisits-an-old-chat)
  * [Use case: User deletes an old chat](#use-case-user-deletes-an-old-chat)
  * [Use case: User sends a chat message](#use-case-user-sends-a-chat-message)
* [Dashboard (example) use cases](#dashboard-example-use-cases)  
  * [Use case: Viewing health data on dashboard](#use-case-viewing-health-summary-on-dashboard)  
  * [Use case: User completes health goals](#use-case-user-completes-health-goals)  
  * [Use case: User wants to edit heart data](#use-case-user-wants-to-edit-heart-data)  

<br/>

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


<br/>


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

<br/>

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


**Alternative path:**<br/>
User updates settings but internet connection is lost<br/>
-> user modifies settings but loses internet connectivity before saving.<br/>
-> system detects the issue and displays: "Connection lost. Changes were not saved."<br/>
-> user must reattempt saving once the connection is restored.

<br/>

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
User enters an invalid email format -> system displays an error message.<br/>
User tries to enter an email already in use -> system notifies the user and prompts them to enter a different email.<br/>
User does not verify the new email -> system does not update the email and continues using the old one.<br/>
User cancels the email change before submitting -> system keeps the existing email.

<br/>

## Chat use cases

### <u>Use case: User navigates to the chat page</u>
**Description:**
User navigates to the chat page in order to start a new chat session or to revisit old ones.

**Primary actor:**
User (logged-in person who wants to chat).

**Goals:**
To start a new chat session or revisit an old chat.

**Stakeholders:**
User, system administrators.

**Pre-conditions:**
User is logged into the application.

**Post-conditions:**
The user has access to the chat page.

**Basic flow:**
* User logs into the application and lands on the dashboard.
* User clicks the Chat option.
* System loads the chat page, displaying things such as:
  * A history of chats the user may have had.
  * A fresh chat session.
  * A button for creating a new chat.
* The user has several paths they can choose to follow after landing on the chat page.


**Alternative path:**<br/>
Something goes wrong during navigation, for example a system error or connection is lost -> Navigation fails and the system displays a message specifying the error, reverting to the original state.

<br/>

### <u>Use case: User starts a new chat</u>
**Description:**
User starts a new chat session with the chatbot.

**Primary actor:**
User (logged-in person who wants to start a new chat).

**Goals:**
To create a new chat session with the chatbot.

**Stakeholders:**
User, system administrators.

**Pre-conditions:**
User is logged into the application and on an existing chat session.

**Post-conditions:**
A new chat is created for the user.

**Basic flow:**
* User is logged in and looking at an existing chat session.
* User clicks the "New chat" button.
* A fresh chat session is shown to the user.

**Alternative paths:**<br/>
* User is on the dashboard -> User navigates to the chat page and is shown a new chat session.
* Something goes wrong during chat creation, for example a system error or connection is lost -> Creation fails and the system displays a message specifying the error, reverting to the original state.

<br/>

### <u>Use case: User revisits an old chat</u>
**Description:**
User revisits an old chat they had with the chatbot.

**Primary actor:**
User (logged-in person who has chat history).

**Goals:**
To continue or to look at a previous chat session.

**Stakeholders:**
User, system administrators.

**Pre-conditions:**
User is logged into the application and has existing chat sessions.

**Post-conditions:**
An old chat session is displayed to the user.

**Basic flow:**
* User logs into the application and lands on the dashboard.
* User clicks the Chat option.
* User clicks an old chat session in their history.
* The old chat session is displayed to the user.

**Alternative path:**<br/>
Something goes wrong showing the chat, for example a system error or connection is lost -> Showing the chat fails and the system displays a message specifying the error, reverting to the original state.

<br/>

### <u>Use case: User deletes an old chat</u>
**Description:**
User deletes a chat session in their chat history.

**Primary actor:**
User (logged-in person who has chat history).

**Goals:**
To delete a chat session the user had with the chatbot.

**Stakeholders:**
User, system administrators.

**Pre-conditions:**
User is logged into the application and has existing chat sessions.

**Post-conditions:**
The chat session is deleted and no longer displayed in the history.

**Basic flow:**
* User logs into the application and lands on the dashboard.
* User clicks the Chat option.
* User clicks the settings button of a chat session in their history.
* User clicks the delete option and confirms the selection.
* The chat is deleted from the user's history.

**Alternative paths:**<br/>
* Something goes wrong deleting the chat, for example a system error or connection is lost -> Deleting the chat fails and the system displays a message specifying the error, reverting to the original state.
* User doesn't confirm deleting the chat session -> The chat remains in the history.

<br/>


### <u>Use case: User sends a chat message</u>
**Description:**
User sends a message in a chat session.

**Primary actor:**
User (logged-in person sending a chat message).

**Goals:**
To send a chat message to the chatbot and receive a response.

**Stakeholders:**
User, system administrators.

**Pre-conditions:**
User is logged into the application.

**Post-conditions:**
The user's message is sent and a response from the chatbot is received.

**Basic flow:**
* User logs into the application and lands on the dashboard.
* User clicks the Chat option.
* A new chat session is displayed alongside possible chat history on the side.
* User sends a message in the new chat session or in one of the old ones.
* A response from the chatbot is received.

**Alternative path:**<br/>
Something goes wrong during sending the chat or receiving a response, for example a system error or connection is lost -> Sending the message or receiving a response fails and the system displays a message specifying the error, allowing the user to resend the message.

## Dashboard (example) use cases

### <u>Use Case: Viewing Health Summary on Dashboard</u>  

**Description:**  
User accesses the dashboard to view an overview of their heart health metrics, including heart rate, blood pressure, sleep quality, and other tracked health data.  

**Primary Actor:**  
User (a registered person monitoring their health).  

**Goals:**  
Gain insights into personal heart health and track progress over time.  

**Stakeholders:**  
User, system administrators, healthcare professionals (indirectly if information is shared by the user).  

**Pre-conditions:**  
User is logged into the application, user has previously logged health data (either manually or via integrations), system has stored and processed the user's health metrics.  

**Post-conditions:**  
User sees an overview of their key health metrics, user can take further actions, such as logging new entries or interacting with the chatbot for insights.  

**Basic Flow:**  
* User logs into the application and lands on the dashboard.  
* System displays the following health metrics:  
  * Heart rate (latest entry + trend graph).  
  * Blood pressure (recent readings).  
  * Step count and physical activity progress.  
  * Sleep tracking (last recorded sleep duration & quality).  
* User reviews their health data and identifies trends.  
* User takes optional actions:  
  * Logs new health data.  
  * Adjusts health goals.  
  * Opens the chatbot for personalized recommendations.  

**Alternative Path:**  
* No health data available:  
  * System displays a message: *"No health data found. Start logging now!"*  
  * User is guided to input their first health entry.  


### <u>Use Case: User Completes Health Goals</u>  

**Description:**  
User marks health-related goals as complete through the dashboard interface.  

**Primary Actor:**  
User (a registered person tracking their health progress).  

**Goals:**  
Track and acknowledge completion of daily or weekly health goals.  

**Stakeholders:**  
User, system administrators.  

**Pre-conditions:**  
User is logged into the application, user has previously set personalized health goals, system has stored these goals on the dashboard.  

**Post-conditions:**  
User’s completed goals are marked and updated in the dashboard, system updates user’s goal progress metrics, system provides motivational feedback or acknowledgement.  

**Basic flow:**  
* User accesses the dashboard.  
* User sees current health goals (e.g., 7000 steps, sleep duration, exercise duration).  
* User marks a specific goal as **“Completed”**.  
* System updates the goal’s status on the dashboard.  
* System visually indicates successful goal completion (e.g., green checkmark, progress bar update).  
* System displays a motivational message in **Accomplishments** (e.g., *"Great job completing your goal today!"*).  
* System may prompt user to set a new goal or maintain current goals.  

**Alternative path:**  
* **User marks goal as completed by mistake:**  
  * User clicks to undo the goal completion via checkmark.  
  * System resets the goal to “Incomplete” status.  


### <u>Use Case: User Wants to Edit Heart Data</u>  

**Description:**  
User modifies previously logged heart health data, such as heart rate, blood pressure, or other cardiovascular-related metrics, through the dashboard interface.  

**Primary Actor:**  
User (a registered person tracking their heart health).  

**Goals:**  
Update heart-related data to ensure accuracy and maintain correct health records.  

**Stakeholders:**  
User, system administrators, healthcare professionals (if user shares data).  

**Pre-conditions:**  
User is logged into the application, user has previously logged heart health data, system has stored and displayed this data in the dashboard.  

**Post-conditions:**  
User’s heart data is successfully updated, system recalculates trends and insights based on the new data, system ensures that the updated data is saved and accessible.  

**Basic flow:**  
* User accesses the dashboard.  
* User navigates to the **Heart Data** section.  
* User selects an existing heart health entry (e.g., heart rate, blood pressure).  
* User clicks the **"Edit"** option.  
* System allows the user to modify the selected entry.  
* User enters new data and confirms the changes.  
* System updates the heart data and refreshes any related metrics or trends.  
* System displays a confirmation message indicating that the data has been successfully updated.  

**Alternative paths:**  
* User enters an invalid value -> system detects incorrect formatting (e.g., text instead of numbers) -> system displays an error message and prompts the user to enter a valid value.  

* User cancels the edit -> user exits the edit mode before saving changes -> system retains the original heart data without modifications.  

* System fails to update the data -> system encounters an issue while saving the changes -> system notifies the user: *"Unable to update heart data. Please try again later."*  
