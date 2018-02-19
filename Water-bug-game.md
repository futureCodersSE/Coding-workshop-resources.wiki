## Before you start you will need to know how to:
* Open a scenario  
* Reset and run a scenario  
* Add code to the Act() method for an actor
* Add code to call a method in a class  
* Write an 'if' statement  

## You are going to make this game

![waterBugGame](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/waterBugGame.png)  

[Download and try out the waterBug game](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/bugs.jar)  

**Instructions for playing game**  
Click Run  
The WaterBug will start to move forward until it gets to the edge.  
The frog will chase the WaterBug and will eat it if it catches it.  
You can control the WaterBug by using the left and right arrow keys.  
If the WaterBug hits a rock it will stop for a second and then the rock will disappear.  
Once the WaterBug has removed all the rocks it will become poisonous and when the frog catches it up, the frog will die.  
When the frog dies, the game ends.  


## Build the game, following the instructions

[Download the template scenario](https://github.com/futureCodersSE/Coding-workshop-resources/tree/WaterBugGame)  

Change the branch to WaterBugGame (see ringed area on left) and then Download the Zip file (click on Clone or Download, then click on Download ZIP)  

![Download from gitHub](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/gitHubBugsFolder.PNG) 

** When the folder has downloaded, unzip it, go into the Bugs folder and double click on the file project.greenfoot.**  

## Exercise 1 - control the WaterBug  

WaterBug action (in the Act() function):  
* move forward by 4
* when the left arrow key is pressed, turn left by 3 degrees  
* when the right arrow key is pressed, turn left by 3 degrees

Reference for turning:  

 ![WaterBug turn right and left](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/turnRightLeft.PNG)  

Test for turning:    
1. run the game and don't press any keys - the WaterBug should move forward and will get stuck at the right edge.  
2. run the game and hold the left arrow key down - the WaterBug will move in an anti-clockwise circle.      
3. run the game and press the right arrow key - the WaterBug will move in a clockwise circle.  
4. run the game and use the right and left arrow keys to move the WaterBug.  


## Exercise 2  - WaterBug stops at a Rock

Amend the WaterBugs Act() function so that it ONLY moves if it isn't touching a Rock  

Reference for moving only if not touching a Rock:  

![Turn with arrow keys](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/touchingRock.PNG)   

Test for moving only if not touching a Rock:
1. run the game and move the WaterBug to a Rock, it will stop when it hits the Rock.  
2. run the game and move the WaterBug to another Rock, it will stop when it hits the Rock.  

## Exercise 3 - Rock destroys itself when a WaterBug hits it  

Rock action (in the Act() function):  
* if a WaterBug is touching it, it will remove itself

Reference for a Rock to remove itself is a WaterBug is touching it:  

![Remove Rock](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/RemoveRock.PNG)  

Test for Rock removing itself is a WaterBug touches it:
1. run the game and move the WaterBug to a Rock, the Rock disappears.  
2. run the game and remove all Rocks.  

## Exercise 4 - Rock waits for a second before removing itself

Rock action (in the Act() function):  
* if a WaterBug is touching it, it will wait for a count of 50, then will remove itself  

Reference for a Rock to wait:  

![Rock timer](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/timingRockRemoval.PNG)  

To be able to run the code with a timer, you will need to **declare a variable called timer, above the Act() method and set it to 50**  (Hint:  *int timer = 50;*).  

Test for Rock to wait for a count of 50 before removing itself:
1. run the game and move the WaterBug to a Rock, the Rock disappears after around a second.
2. run the game and remove all Rocks, there is a wait before each Rock disappears.  

## Exercise 5 - Frog moves one space at a time

Add code to the Frog Act() to get it to move 1 space each time (Hint: *move(1)*).  

Test for moving:  
1. run the game, the Frog will move slowly forward.  

## Exercise 6 - Frog eats the WaterBug when it is the same space and the game stops.  

The Frog will eat the WaterBug only when it is in the same space, not just touching the WaterBug.  

Reference:

![Frog eats WaterBug](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/FrogEatWaterBug.PNG)  

Test for eating WaterBug and stopping game:  
1. run the game, move the WaterBug to the Frog, when they collide the WaterBug will disappear and the game will stop.  

## Exercise 7 - Frog can be poisoned by the WaterBug when all the Rocks are removed.  

If all Rocks has been removed, then the WaterBug will poison the Frog and the game will stop.  

Reference:

![Remove Frog when no Rocks](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/RemoveFrogWhenNoRocks.PNG)  

This will add the logic to the Act() method but it will not know what the line: if(noMoreRocks()){  means.  

You will need to add a new method noMoreRocks() before the final } of your program.  

![No more Rocks](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/noMoreRocks.PNG)  

Test for WaterBug poisoning Frog when all Rocks removed: 
1. run the game, move the WaterBug to the Frog, the WaterBug will disappear and the game will stop (this is to test that this part still works).   
2. run the game, use the WaterBug to remove all the Rocks, move WaterBug to Frog, the Frog will disappear and the game will stop. 

## Exercise 8 - Frog turns towards the WaterBug so that it can move towards it.

Before the Frog moves or checks that the WaterBug is in the same space as it, it should turn towards the WaterBug.  

Reference: 

![Turn to WaterBug](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/TurnToWaterBug.PNG)  
This is a new method and should be added to the bottom of your program, just above the last }.  
You will need to add this line to the Act() method as the first thing that the Frog will do when it Acts - *turnToWaterBug();*  

Test for Frog turning towards WaterBug before moving each time it Acts.  
1. run the game, the Frog should immediately turn in the direction of the bug and as it moves it should keep changing direction to face the bug.  

## Final testing

Test that all the tests in this page still work.  

1. run the game and don't press any keys - the WaterBug should move forward and will get stuck at the right edge.  
2. run the game and hold the left arrow key down - the WaterBug will move in an anti-clockwise circle.      
3. run the game and press the right arrow key - the WaterBug will move in a clockwise circle.  
4. run the game and use the right and left arrow keys to move the WaterBug.  
5. run the game and move the WaterBug to a Rock, it will stop when it hits the Rock.  
6. run the game and move the WaterBug to another Rock, it will stop when it hits the Rock.  
7. run the game and move the WaterBug to a Rock, the Rock disappears.  
8. run the game and remove all Rocks.  
9. run the game and move the WaterBug to a Rock, the Rock disappears after around a second.
10. run the game and remove all Rocks, there is a wait before each Rock disappears.  
11. run the game, the Frog will move slowly forward.  
12. run the game, move the WaterBug to the Frog, when they collide the WaterBug will disappear and the game will stop.  
13. run the game, move the WaterBug to the Frog, the WaterBug will disappear and the game will stop (this is to test that this part still works).   
14. run the game, use the WaterBug to remove all the Rocks, move WaterBug to Frog, the Frog will disappear and the game will stop. 
15. run the game, the Frog should immediately turn in the direction of the bug and as it moves it should keep changing direction to face the bug.  
