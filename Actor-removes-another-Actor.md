To get an Actor to remove another Actor requires two things:  

1.  Detect that the other actor is in the same space as this one (ie it is touching)  
2.  Remove the other actor.

If the actors were a Ant and a Frog and the Frog is going to 'eat' the Ant then you would add the following code to the Frog's Act method:  

### First, get the Frog to move   

Add the instruction to move into the Frog's Act method:
  
*move(4)*  

Test for moving:  
1.  Add a Frog to the world, Click the play button.  The Frog should move in a straight line until it gets to the edge of the world, then stop.  

### Now add an Ant to the world  

Add a new Actor called Ant.  Place one Ant in the world where the Frog will move to it.   

Test for Frog moving to Ant:  
1.  Add a Frog to the world, add an Ant to the world in the Frog's path.  Click the play button.  The Frog should move in a straight line, moving through the Ant , until it gets to the edge of the world, then stop.

### Add the code to get the Frog to remove the Ant when it is in the same space as it.  

Use the Greenfoot command, getOneObjectAtOffset(0,0, Ant.Class);   
This means *get a reference to any Ant that is in exactly the same space as me.  

Then if the Frog has detected that an Ant is in the same space, it will ask the world (getWorld()) to remove the Ant.  

![Frog removes Ant](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/GreenfootHow-Tos/FrogRemoveWaterBug.PNG)  

Test for Frog removing Ant:  
1.  Add a Frog to the world, add an Ant to the world in the Frog's path.  Click the play button.  The Frog should move in a straight line.  When it reaches the Ant , the Ant will disappear.  The Frog will keep moving until it gets to the edge of the world, then stop.  

[Back to contents](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/greenfoot) --|-- [Next tutorial - Detecting the state of the world and stopping the game](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/detecting-the-state-of-the-world-and-stopping-the-game)