## You should already know:
* How to create a world with a background
* How to add an actor with an image
* How to program an actor to move
* How to program an actor to turn
* Make an actor turn by 1 degree if an arrow key is pressed

## Let’s get our actor to turn by 1 degree clockwise if the right arrow key is pressed.  

The Greenfoot instruction for checking if the right arrow key has been pressed is: 
<pre>
	Greenfoot.isKeyDown(“right”);
</pre>
The arrow keys are named after their direction so the right arrow key is called “right”,other keys are named after the letter that would be typed so the a key is called “A” or “a” (both do the same thing).

**BUT**

Greenfoot.isKeyDown(“right”) is a question not an instruction so it needs to go with an instruction.  

## Selection

Sometimes you want the program to do something **only if** something has happened (like a key being pressed).

For this you use an **if statement**  
<pre>
	if(Greenfoot.isKeyDown(“right”)){
		//add the code in here that should run if the right arrow key is pressed
	}
</pre>
To turn if the right key is pressed use this code:
<pre>
	if(Greenfoot.isKeyDown(“right”)){
		turn(1);
	}
</pre>
**Try this out and then add another instruction underneath it to turn -1 degrees if the left arrow key is pressed.**

## Moving up, down, left and right with the arrow keys
Sometimes, rather than turning a little bit at a time you want your actor to turn and face a particular direction. 
 Sometimes this might be up, down, left and right.

If up is 0 degrees, then down is 180 degrees, left is 270 degrees and right is 90 degrees.

The instructions are similar to turning but use setRotation instead.  
e.g. 
<pre>
	if(Greenfoot.isKeyDown(“up”)){
		setRotation(0);
	}
</pre>
**BUT **- the degrees will depend on the way your actor is facing at the start - adjust the degrees to make it look right.  

[Back to contents](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/greenfoot) --|-- [Next tutorial - Controlling direction with arrow keys](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/actor-moves-in-direction-of-key-press)