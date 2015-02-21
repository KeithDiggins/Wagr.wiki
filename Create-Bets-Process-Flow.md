# Initial Bet Creation

Purpose: To create a new bet record on the client side, which will be ultimately stored on the server side.  Each bet record will be logged into the system with the following fields:

1) Bet ID: Primary key.  Integer, automatically generated.  
2) Bet Name: Alpha-numeric text field.  50 character limit.  
3) Bet Description: Alpha-numeric text field.  250 character limit.  
4) Bet Win Condition: Option string.  Four options will be made available:  
   4a. Highest Number: Each user will be be assigned a trackable number.  This number can be moved up or down by an administrator.  The winner of the bet will be whoever has the highest number as of the bet resolution time and date.  An example of when to use this win condition would be a bet on who can drink the most beers over a period of time.  
   4b. Lowest Number:  Each user will be assigned a trackable number.  This number can be moved up or down by an administrator.  The winner of the bet will be whoever has the lowest number as of the best resolution time and date.  An example of when to use this win condition would be a bet on who can achieve the lowest score in a game of golf.  
   4c. Closest Number:  Each user will be able to bet a number.  During the Set-Bet Period, he will be able to change the number.  The administrator will be able to set an optional control to keep any two users from betting the same number, but that will not be a requirement.  The winner will be whoever is closest to a winning number, without going over.  An example would be a bet on how many Jelly Beans are in a jar.  
   4d. Pick The Winner: Each user will select an option from a pick-list.  The administrator will be able to set an optional control to keep any two users from betting the same number, but that will not be a requirement. 
5) Winning options: An array which tracks all possible Winning Options if "Pick the Winner" is selected.
6) Bet Exclusiveness: A boolean field which tracks whether two users can set the same bet   
7) Bet Group: An array which tracks all of the User records associated with the bet. 
8) Participant Counter: Counts number of participants in bet  
9) Winning Value: The winning value determined by the administrator.  Currently will be text amount.  
10) Winning User(s): Array determining winning user IDs.  
11) Monetary Prize:  A boolean field denoting whether there is a monetary prize  
12) Prize Amount: If prize is monetary, a currency field.  Otherwise text.  


Assumptions:  
1) When the "Closest Number:" option is selected, the system will always assume the winner to be the person with the closest guess who has not gone over.  Currently, no option exists which allows users to go over.  
2) The user will not be allowed to move forward on the screen by swiping or pressing next until he has completed the required actions on the screen.

# Part 1: Navigating to Create Bet screen.

1) Select menu icon in top-left portion of screen  
2) Select "+Create Bet" Option.
3) You will be directed to the Create Bet Screen.  
4) A bet object will be created on the client side with all of the same fields specified above except for Bet ID.

# Part 2: Screen 1 - Bet Name and Description

Required actions: Population of Bet Name and Bet Description fields.

1) Two text fields will be on this screen with the following captions: Bet Name and Bet Description.  There will also be a "next" button.  
2) Bet Name: limited to 50 characters.  
3) Bet Description: Limited to 250 characters.  
4) When either the Next Button is selected or the screen is swiped left, the following updatsd will be made to the Bet Object:  
   4a) The Bet Name field will populate with value of the Bet Name field on Screen 1.
   4b) The Bet Description field will populate with value of the Bet Description field on Screen 1.
5) User will be moved to screen 2.

# Part 2: Screen 2 - Bet Win Condition  

Required Actions: Selection of a Win Condition from the Pick List.  

1) A header at the top of the screen states "Select Win Condition."  A pick list gives the user four options:  
  1a) Highest Number  
  1b) Lowest Number  
  1c) Closest Number  
  1d) Pick the winner  
2) A checkmark field with caption "No Two Bets Can Be the Same" will be available.  
3) A "Next" button will be at the bottom of the screen.  
4) When the user either swipes to the left or right or clicks the "Next" button, the Bet Win Condition field will populate with the selection.  The "Bet Exclusiveness" field will be entered as "True" if the field is checked, false if unchecked.  
5) If Win Condition is 1a, 1b or 1c, move on to Part 3.  If it is 1d, move on to Part 2a.  

# Part 2a: Screen 2a: Pick the Winner Options  

Required Actions: Addition of at least two winning options.  

1) A header is at the top of the screen "Add At Least Two Winning Options".  
2) An option counter on the top-left side of the screen will display the number of options available. It should initially display at zero.  
3) A text box will display on the screen with caption "Add Winning Option."  
4)   
