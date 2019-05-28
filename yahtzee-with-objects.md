# Create a working Yahtzee game

Download the partly created Yahtzee game [from here](https://drive.google.com/open?id=1ihXggHLHCnnn3RUvgQNd-e7wz0WmohyX)

Re-write the game using object-oriented Javascript (classes and prototype functions)

## Dice Objects

Can be selected  
Can roll - gets a random number between 1 and 6  
Can getDiceValue - returns the value of the dice to the caller  


## Player Objects

Create 5 new dice on start  
Starts a new turn (selects all dice, then rolls them all)  
Checks for Yahtzee and puts up an alert if it is rolled  
Selects dice as the user clicks on them to roll again  
Counts the number of times the player has rolled in this turn (maximum 3)  
Places the relevant score in a box that the user clicks on when finished their turn  
Calculates the score after each turn  
Returns the score to the game when asked  


## Game Objects

Creates 2 new players  
Gets each player to take turns, alternately, until each has taken 13 turns  
Displays the game winner (the one with the highest score) at the end of the game.  



