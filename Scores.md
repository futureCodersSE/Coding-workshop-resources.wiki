# Scoring the game

An actor often has a score.  This might be something that counts up each time it does something, or it might be something that counts down, like health

A simple way to implement a score would be to create a variable in the actor and an instruction to ask the world to show the score on the screen..

## Declaration and initialisation of the score variable
This code is the declaration and initialisation  of the score variable (ie it creates the variable to hold the number and initially sets its value to 0 as this is a counting up score).
<pre>
    private static int score = 0;
</pre>

## Changing the score

First decide when the score should change.  Let’s assume that you have a game where an elephant is travelling around and it destroys rocks when it hits them.  It’s score goes up by 10 each time it hits a rock..
<pre>
        if(isTouching(Rock.class)){
            getWorld().removeObject(getOneObjectAtOffset(0,0,Rock.class));
            score++;
        }
</pre>

## Showing the score in the world
The score is associated with the Elephant but we want the world to be able to show it.

SO… we add a function to the Elephant to allow the world to get its score.
<pre>
    public int getScore(){
        return score;
    }
</pre>
### ADD THIS UNDERNEATH THE public void act() FUNCTION

### Now we can get the world to show the Elephant’s current score every time it acts:

It makes sense to get the Elephant world to remember the elephant rather than just add it.

To do this, you will need a variable to hold the Elephant.  Add this at the top of the class.
<pre>
public class ElephantWorld extends World
{
   		 Elephant nelly = new Elephant(); 
</pre>

_nelly _is a variable that is **GLOBAL **to the ElephantWorld class.  This means that all functions in the class should be able to access it.  SO, you need to declare outside all functions but inside the class.

Now replace the line:
<pre>
	addObject(new Elephant(), 300, 200);
</pre>
With the line:  
<pre>
	addObject(nelly, 300, 200);
</pre>
Now the world has remembered the Elephant, it is called nelly and it can show nelly’s score using this instruction:
<pre>
	showText(”Score “ + nelly.getScore(), 280, 40);
</pre>

This shows the score value centred on the co-ordinates 280,40.

![Score](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/score.PNG) 

## Showing the score at the start:

Add the line:
<pre>
     showText("Score " + nelly.getScore(), 280, 40);
<pre>
to the public ElephantWorld() function.  Add it at the top of the function.

## Showing the current score:

Add the line showText("Score " + nelly.getScore(), 280, 40); to the public void act() function as shown:
<pre>    public void act(){
        showText("Score " + nelly.getScore(), 280, 40);
        if(getObjects(Rock.class).isEmpty()){
            Greenfoot.stop();
        }
    }
<pre>

[Back to contents](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/greenfoot) --|-- [Next tutorial - Worlds and Actors](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/flags)