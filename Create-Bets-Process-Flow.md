# Initial Bet Creation

Purpose: To create a new bet record.  Each bet record will be logged into the system with the following fields:

1) Bet ID: Primary key.  Integer, automatically generated.
2) Bet Name: Alpha-numeric test field.  50 character limit.
3) Bet Description: Alpha-numeric text field.  50 character limit.
4) Bet Win Condition: Option string.  Four options will be made available:
   4a. Highest Number: Each user will be be assigned a trackable number.  This number can be moved up or down by an administrator.  The winner of the bet will be whoever has the highest number as of the bet resolution time and date.  An example of when to use this win condition would be a bet on who can drink the most beers over a period of time.  
   4b. Lowest Number:  Each user will be assigned a trackable number.  This number can be moved up or down by an administrator.  The winner of the bet will be whoever has the lowest number as of the best resolution time and date.  An example of when to use this win condition would be a bet on who can achieve the lowest score in a game of golf.
   4c. Closest Number:  Each user will be able to bet a number.  
   4d. Pick The Winner: Winner will have selected
5) Bet Group: An array which tracks all of the User IDs associated with the bet.
6) Bet Pa
7) Bet Administrator(s)

1) Select menu icon in top-left portion of screen
2) Select