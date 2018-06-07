### A timer can be used to end a game after a certain period of time.

Timers are, essentially, counters.  The best place to put timer code is dependent on the function of the time.  For instance, if an Elephant would expire 10 seconds after it was created then the code should probably go in the elephant.  If the timer is timing the whole game then it should go in the world.

A simple way to implement a timer would be to create a variable to hold a number and then to reduce that number by one each time the world acts.
<pre>
	private static int timer = 30000 * 50; //set the timer to count 30000 times
</pre>
There are 1000 milliseconds in a second so 30000 is technically 30 seconds.  However, you will need to take into account the speed of the game loop and multiply this up (in this case it assumes a speed of 50).
	
## Declaration and initialisation of the variable
This code is the declaration and initialisation  of the timer variable (ie it creates the variable to hold the number and initially sets its value to 3600.

To get the timer to countdown you will need to add an instruction to reduce the timer by 1 each time the world or actor acts.
<pre>
	timer--;
</pre>
When the timer gets to 0 or less, the game should end, the code below should be added to the act() function.:
<pre>
	if(timer <= 0){
		Greenfoot.stop();
	}
</pre>

## To display the timer state on the screen you can use showText(“text to show”, x, y);
e.g.
<pre>
	showText(“Time left: “ + timer, 120, 40);
</pre>
This shows the timer value centred on the co-ordinates 120,40.

![Showing the timer](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/Timer.PNG) 

## Showing the timer value at the start:

Add the line showText(“Time left: “ + timer, 120, 40); to the public MyWorld() function.  Add it at the top of the function.

## Showing the current value of the timer:

Add the line showText(““Time left: “ + timer, 120, 40) to the public void act() function as shown:
<pre>
    public void act(){
        timer--;
        showText("Time left: " + timer, 120,40);
        if(timer <= 0){
            Greenfoot.stop();
        }
    }
</pre>

[Back to contents](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/greenfoot) --|-- [Next tutorial - Worlds and Actors](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/scores)