To get an Actor to move only when a key is pressed, we need to put a condition on moving.  

Let's start by getting an actor to move only when the right arrow key is pressed (as this is usually the direction that the Actor is facing).  

We need to add an *if* statement before the instruction to move so that it will only move if a particular thing has happened.  In our case, the thing that needs to happen is that the right arrow key is pressed.  
<pre>
       if(Greenfoot.isKeyDown("right")){  
            //move one space to the right  
       }  
</pre>
We also need to tell it where to move to, as this will depend on the direction.  To do this, we need to know where it is, then we can tell it to move one space in the right direction.

To find out where the actor is at the moment:

<pre>
     int x = getX();
     int y = getY();
</pre>
x and y now have the co-ordinates of the current position of the actor.  To move it, we just need to add or subtract one from either the x or the y co-ordinate.

So, let's get the Actor to turn and move left when the left arrow key is pressed and turn and move right when the right arrow key is pressed.  

To do this we will need to find out where it is, then tell it to set its new location 1 space to the left.
<pre>
        int x = getX();
        int y = getY();
        if(Greenfoot.isKeyDown("left")){  
            setLocation(x-1, y);  //change x co-ordinate one place to left by subtracting one from left co-ordinate
        }  
</pre>

Test for moving left:  
1.  Place the Actor in the world and click the Play button.  The Actor will not move.      
2.  Place the Actor in the world and click the Play button.  Press the left arrow key.  The Actor moves one place to the left.
3.  Place the Actor in the world and click the Play button.  Press the right arrow key. The Actor will not move.

Now we can add code to get it to move right if the right arrow key is pressed.  To do this we can add an else statement (ie the left arrow key wasn't pressed so let's check if the right arrow key was pressed).

<pre>
        int x = getX();
        int y = getY();
        if(Greenfoot.isKeyDown("left")){  
            setLocation(x-1, y);  //change x co-ordinate one place to right
        }  
        else if(Greenfoot.isKeyDown("right")){  
            setLocation(x+1, y);  //change x co-ordinate one place to left
        }   
</pre>
Test for moving right and left:  
1.  Place the Actor in the world and click the Play button.  The Actor will not move.  
2.  Place the Actor in the world and click the Play button.  Press the right arrow key.  The Actor will move to the right.    
3.  Place the Actor in the world and click the Play button.  Press the left arrow key, then press the right arrow key.  The Actor will move in the right direction for the arrow key pressed.  

### Now add the other two directions:  
<pre>
        int x = getX();
        int y = getY();
        if(Greenfoot.isKeyDown("left")){  
            setLocation(x-1, y); 
        }  
        else if(Greenfoot.isKeyDown("right")){  
            setLocation(x+1, y);  
        }  
        else if(Greenfoot.isKeyDown("up")){  
            setLocation(x, y-1);  
        }  
        else if(Greenfoot.isKeyDown("down")){  
            setLocation(x, y+1);  
        }  
</pre>
Test for arrow keys controlling the Actor:  
1.  Place an Actor in the world and click the Play button.  The actor will move right when the right arrow key is pressed, left when the left arrow key is pressed, up when the up arrow key is pressed and down when the down arrow key is pressed.  When no key is pressed it stays still.  

**TRY THIS** change the keys that control the Actor to a (left) s (down) d (right) and w (up).  

[Back to contents](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/greenfoot) --|-- [Next tutorial - Create a wall of obstacles using repetition](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/create-a-wall-of-obstacles)  