To get an Actor to move only when a key is pressed, we need to put a condition on moving.  

Let's start by getting an actor to move only when the right arrow key is pressed (as this is usually the direction that the Actor is facing).  

We need to add an *if* statement before the instruction to move so that it will only move if a particular thing has happened.  In our case, the thing that needs to happen is that the right arrow key is pressed.  

       if(Greenfoot.isKeyDown("right")){  
            move(4);  
        }  

Test for moving:  
1.  Place the Actor in the world.  Click Play.  The Actor should not move.
2.  Place the Actor in the world.  Click Play.  Press the right arrow key.  The Actor should move right. 

Now let's get the Actor to turn and move left when the left arrow key is pressed and turn and move right when the right arrow key is pressed.  

To do this we will need to tell it to face the other way.  We will do this by setting its rotation to 180 for left and to 0 for right.  
  
        if(Greenfoot.isKeyDown("right")){  
            setRotation(0);  
            move(4);  
        }  
        else if(Greenfoot.isKeyDown("left")){  
            setRotation(180);  
            move(4);  
        }   

Test for moving right and left:  
1.  Place the Actor in the world and click the Play button.  The Actor will not move.  
2.  Place the Actor in the world and click the Play button.  Press the right arrow key.  The Actor will move to the right.  
3.  Place the Actor in the world and click the Play button.  Press the right arrow key.  The Actor will move to the right.  
4.  Place the Actor in the world and click the Play button.  Press the left arrow key, then press the right arrow key.  The Actor will continue to move in the right direction for the arrow key pressed.  

### Now add the other two directions:  

        if(Greenfoot.isKeyDown("right")){  
            setRotation(0);  
            move(4);  
        }  
        else if(Greenfoot.isKeyDown("left")){  
            setRotation(180);  
            move(4);  
        }  
        else if(Greenfoot.isKeyDown("up")){  
            setRotation(270);  
            move(4);  
        }  
        else if(Greenfoot.isKeyDown("down")){  
            setRotation(90);  
            move(4);  
        }  

Test for arrow keys controlling the Actor:  
1.  Place an Actor in the world and click the Play button.  The actor will move right when the right arrow key is pressed, left when the left arrow key is pressed, up when the up arrow key is pressed and down when the down arrow key is pressed.  When no key is pressed it stays still.  

**TRY THIS** change the keys that control the Actor to a (left) s (down) d (right) and w (up).  