# Collision Detection

To get an Actor to detect that it has collided with another Actor requires:  

1.  Detect that the other actor is in the same space as this one (ie it is touching)  

If the actors were a Ant and a Frog and the Frog is going to scream at the Ant then you would add the following code to the Frog's Act method (because the Frog is the one doing the screaming:  

## First, get the Frog to move   

Add the instruction to move into the Frog's Act method:
<pre>  
    move(4); 
</pre>

## Test for moving:  
1.  Add a Frog to the world, Click the play button.  The Frog should move in a straight line until it gets to the edge of the world, then stop.  

## Now add an Ant to the world  

Add a new Actor called Ant.  Place one Ant in the world where the Frog will move to it.   

## Test for Frog moving to Ant:  
1.  Add a Frog to the world, add an Ant to the world in the Frog's path.  Click the play button.  The Frog should move in a straight line, moving through the Ant , until it gets to the edge of the world, then stop.

Add the code to get the Frog to remove the Ant when it is in the same space as it.  

Use the Greenfoot command, getOneObjectAtOffset(0,0, Ant.Class);   
This means get a reference to any Ant that is in exactly the same space as me.  

Then if the Frog has detected that an Ant is in the same space, it will scream.  

Before you can test the scream on collision,you will need to get a scream sound file and put a copy in the sounds folder of your scenario:

[Get the sound file here](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/scream.wav) 

Then add the code to get it to scream when it touches an ant.  You will need to add the full path for finding the scream.wav file:
<pre>
         if(isTouching(Bug.class)){
            	Greenfoot.playSound("C:/…./scream.wav");
       	 }
</pre>


## Test for Frog screaming at Ant:  

1.  Add a Frog to the world, add an Ant to the world in the Frog's path.  Click the play button.  The Frog should move in a straight line.  When it reaches the Ant , there will be a scream sound.  The Frog will keep moving until it gets to the edge of the world, then stop.

[Back to contents](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/greenfoot) --|-- [Next tutorial - Actor remove another actor](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/actor-removes-another-actor)