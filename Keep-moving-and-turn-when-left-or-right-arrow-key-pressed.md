Actor's action (in the Act() function):  
* move forward by 4
* when the left arrow key is pressed, turn left by 3 degrees  
* when the right arrow key is pressed, turn left by 3 degrees

### Get the Actor to move  
Add the line:  
*move(4);*  
to the Act() method.  

Test for moving:  
1.  Click the play button.  The Actor will move in a straight line and stop when it hits the edge.

### Add the lines to get the Actor to turn with the direction keys:

 ![WaterBug turn right and left](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/turnRightLeft.PNG)  

Test for turning:    
1. run the game and don't press any keys - the Actor should move forward and will get stuck at the right edge.  
2. run the game and hold the left arrow key down - the Actor will move in an anti-clockwise circle.      
3. run the game and press the right arrow key - the Actor will move in a clockwise circle.  
4. run the game and use the right and left arrow keys to move the Actor.  
