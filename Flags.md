# Setting flags

You might notice that the score increases much more than 1 each time the Elephant hits a rock.  This is because it takes a bit of time to remove the rock but the elephant is still touching it.  The score will keep going up until the rock disappears.  This is due to the fact that all objects are acting independently and don’t wait for each other.
To combat this you can set a **flag**.

A **flag** is a variable that can take the values _true_ or _false_ only.  This is known as a **boolean **variable.

## Make the flag

**Declare **a boolean variable called _alreadyTouching _to the top of the class so that it is always available to all functions in the class.  **Initialise **its value to _false_.
<pre>
    private static boolean alreadyTouching = false;
</pre>

## Only increase the score if the flag (_alreadyTouching_) is false
Replace:
<pre>
	score++;
</pre>
With:
<pre>
            if(alreadyTouching == false){
                score++;
                alreadyTouching = true;
            }
</pre>
This will prevent the score from being increased if it has already increased while touching the rock.

## TRY IT OUT

## What went wrong?

The first rock only records a score of 1 but then the score doesn’t go up anymore!  Why is this?

Well, if you set alreadyTouching to true to stop the score going up while the elephant is still hitting the same rock, then you will need to release it when the elephant moves away (ie set it back to true).

The following code will do this.  Set the flag to true whenever the elephant is not touching a rock:
<pre>
        if(isTouching(Rock.class)){
            getWorld().removeObject(getOneObjectAtOffset(0,0,Rock.class));
            if(alreadyTouching == false){
                score++;
                alreadyTouching = true;
            }
        }
        else{
            alreadyTouching = false;
        }
</pre>

## TEST THIS - hopefully it should work.  

[Back to contents](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/greenfoot) --|-- [Next tutorial - Blocking and Bouncing](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/blocking+and+bouncing)  
