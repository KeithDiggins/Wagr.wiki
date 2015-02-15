## Page 1: Wagr Login Screen

Purpose: To log-in to the Wagr application using a Facebook authentication process.

Assumptions: 1) Facebook authentication will be used for all users.  2) You MUST have a Facebook account to create a user record.  3) Once you log in through your Facebook account initially, you will be automatically logged into the app in the future.

1) From opening screen, directed to "Log In Through Facebook" button.  
2) When selected, a Facebook log-in screen will pop up.  User will be asked to log in through Facebook credentials.  
3) User clicks "Complete" button from Facebook authentication screen.  
4) If the user ID / Password combination is incorrect, a "Log-In Failed" user message will display at the bottom of the log-in screen.  User will have the ability to attempt log-in again.  
5) If the user's Facebook log-in application is correct, the system will authenticate if the user's Facebook ID already has an associated user record in the database.  
   5a) If user ID already exists associated with Facebook user-name, the user will be logged in using existing   record.  
   5b) If user record does not exist, a new user ID will be auto-generated, and the user will be logged in under the User ID.  
   
## Test Case 1 - Log-In Failure

1) Open up Wagr app.  
2) Select "Log-In Through Facebook" button from bottom of the screen.  
3) In the Facebook log-in screen, enter incorrect log-in credentials (test with both incorrect user name / incorrect password)  
4) Verify that user is unable to proceed past log-in screen.  
5) Verify that no user record is created.  
6) Verify that error message "Log-In Failed" is displayed.
7) Verify user is able to log-in once again.

## Test Case 2 - Log-In As New User

1) Open up Wagr app.  
2) Select "Log-In Through Facebook" button from bottom of the screen.  
3) In the Facebook log-in screen, enter correct log-in credentials.  
4) Verify that user is directed to the Wagr home screen.   
5) Verify on the back end that a new user record was created.  

## Test Case 3 - Log-In As Existing User

1) Open up Wagr app.  
2) Select "Log-In Through Facebook" button from bottom of the screen.  
3) Verify that user is logged in automatically to his existing user record.