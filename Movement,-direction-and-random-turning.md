## Actors already know how to move.

You tell an actor to move one place using the following instruction:
<pre>
	move(1);
</pre>

It will move in the direction it is currently facing.

## Try getting an actor to move.
* Create a new world with a background image
* Create a new actor subclass with an image and a name (starting with a capital)
* Add code in the world to add the actor in the middle of the world

Add the move(1); instruction to the public void act() function:
<pre>
    public void act() 
    {
        // Add your action code here.
        move(1);
    }    
</pre>

Click on the Act button below the world in the main Greenfoot window.  This will make the actor run the code in the public void act() function ONCE

![Greenfoot controls](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/Controls.PNG)

Keep clicking Act and your actor should move across the world in one direction.

Click Reset to move the actor back to the middle, then click Run.  The actor will move to the edge of the world (it has already been programmed to stop at the edge).

## Speed slider

Slow it down by moving the Speed slider to the left (click Reset, then Run to see the effect).  Set the speed to where it works best for your game.  

## Set the speed using code
Work out, with the slider,  what the best speed is for your game.  Work out about what speed this is (it will be between 0 and 100 and the markers on the slider will help you to estimate where it is).

Add this code to your WORLD code, after the line super(600,400,1);
<pre>
	Greenfoot.setSpeed(60); //set the number to the speed you want
</pre>  

This instruction has Greenfoot at the start as it relates to something that is part of Greenfoot itself and not part of your world.  

## Changing direction, actors already know how to turn
Your actor will have a starting direction, which is 0 degrees.

![Actor starting position](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/BeeZero.PNG )

You can change the direction your actor is pointing in (its rotation) using setRotation( degrees).

This instruction will point the actor 90 degrees clockwise from where it started.
<pre>
	setRotation(90);
</pre>
Add setRotation(90);  to the public void act() function for your actor before the move(1); instruction.
<pre>
	setRotation(90);
	move(1);
</pre>

![Actor rotated by 90 degrees](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/Bee90.PNG)

**Try changing the direction by changing the degrees in setRotation()**

## Turning
Rather than setting a specific direction you can tell the actor to turn a number of degrees.
<pre>
	turn(1);  //turns the actor 1 degree clockwise

	turn(-1);  // turns the actor 1 degree anti-clockwise
</pre>

**Try it out** - if your actor just turns in circles, try move(10) instead of move(1) to make it move more between turns

## Random turning (introducing variables)

You could get an actor to turn in random directions by generating a random number and turning by this number of degrees.

A variable is a place to store some data while the game code needs to use it.  Variables have names that indicate what they are storing.  For example to store a number of degrees for the actor to turn you might make a variable called turnDegrees.  Variables also have types which allow the computer to know what sort of data is being stored and how much memory to allocate for that data.  turnDegrees will have the type ‘int’ which is short for integer, which is a whole number.

Let’s make a variable to hold a random number between 0 and 3:
<pre>
	 //generate a random number between 0 and 3 (minimum is always 0)
	int turnDegrees = Greenfoot.getRandomNumber(3); 
</pre>
Now let’s set the rotation to turnDegrees instead of 90 or any other specific number:
<pre>
	setRotation(turnDegrees);
</pre>
Now try this (you should get some turning the other way.
<pre>
	int turnDegrees = Greenfoot.getRandomNumber(2);
	setRotation(turnDegrees - 4);
	move(1);
</pre>

**Try some other sets of random numbers**  

[Back to contents](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/greenfoot) --|-- [Next tutorial - Controlling moving and direction using the arrow keys](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/controlling-direction-using-the-arrow-keys)