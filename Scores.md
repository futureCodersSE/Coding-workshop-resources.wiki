# Scoring the game

An actor often has a score.  This might be something that counts up each time the actor does something, or it might be something that counts down, like health

A simple way to implement a score would be to create a variable in the actor, some code to change the score at the right time and an instruction to ask the world to show the score on the screen.

## Declaration and initialisation of the score variable
This code is the declaration and initialisation  of the score variable (ie it creates the variable to hold the number and initially sets its value to 0 as this is a counting up score).
<pre>
    private static int score = 0;
</pre>

It needs to go into the section at the top of the actor's class code.

## Changing the score

First decide when the score should change.  Let’s assume that you have a game where an elephant is travelling around and it destroys rocks when it hits them.  It’s score goes up by 10 each time it hits a rock.
<pre>
        if(isTouching(Rock.class)){
            getWorld().removeObject(getOneObjectAtOffset(0,0,Rock.class));
            score = score + 10;
        }
</pre>

This code will go in the elephant's act() function.

## Showing the score in the world
The elephant can ask the world to show the score.

<pre>
    getWorld().showText("Score: " + score, 280, 40);
</pre>

This will get the world and ask it to show the score as text at the coordinates 280, 40.  It should be added just after the code that adds 10 to the score, like this:

<pre>
        if(isTouching(Rock.class)){
            getWorld().removeObject(getOneObjectAtOffset(0,0,Rock.class));
            score = score + 10;
            getWorld().showText("Score: " + score, 280, 40);
        }
</pre>

### Now we can get the world to show the elephant’s current score every time it acts:

This shows the score value centred on the co-ordinates 280,40.

![Score](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/score.PNG) 

## Showing the score at the start:

The code above will start to show the score when the elephant destroys its first rock.  If we want the score to show at the start we need to add some code that will run once at the start.  This code will be placed in a constructor which runs once only, when the elephant is created.  This will show the score as soon as the elephant is placed in the world.

<pre>
     public Elephant(){
        showText("Score " + score, 280, 40);
     }
</pre>

The constructor goes just below the section where you have added the variables (e.g. private static int score;)


[Back to contents](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/greenfoot) --|-- [Next tutorial - Flags](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/flags)  
