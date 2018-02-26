An Actor can destroy itself.  For example, it might be a bomb that needs to disappear after a count of 500.  

You can add code to an Actor to get it to destroy itself but be careful to make sure that no other Actors might destroy this one at the same time as your program will crash.  

A bomb might destroy another actor if they collide and can also destroy itself after a given amount of time.  Here is how to get the bomb to destroy itself.

### Add code to the Bomb to get it to destroy itself after a count of 500.

First get the Bomb to destroy itself straight away.  To do this, add a Greenfoot instruction to ask the world to remove this object:  

  *getWorld().removeObject(this);*

Test for Bomb removing itself:  
1.  Place a Bomb in the world.  Click the Play button.  The Bomb immediately disappears.  

### Add code to get the Bomb to add the timer.

First you will need a timer variable.  This is a piece of member where a number is stored.  If you store the number in memory at the very start and then every time the Bomb acts, take one away from the number, then you can get the Bomb to destroy itself when the timer reaches zero.

First, add the timer variable above the *act()* method

    *  ---------------------------------  
    int timer = 500;
    public void act() 
    {
         getWorld().removeObject(this);
    }  
    *  ---------------------------------  

Then add an instruction **in** the *act() method, to reduce the timer by 1 each time the Bomb acts.  
            
    *  ------------------------------------  
    int timer = 500;
    public void act() 
    {
        timer--;
        getWorld().removeObject(this);
    }  
    *  -----------------------------------  

Test for Bomb working with timer:  
1.  Place a Bomb in the world.  Click the Play button. The Bomb will still disappear immediately because you haven't yet told it to disappear only when the timer has run out.  (The program might eventually crash as the timer becomes a huge negative number).  

### Add code to get the Bomb to disappear only after a timer has counted down to 0.

Lastly, add an *if* statement to get the Bomb to remove itself **only** after the timer has reached 0.  

It will look like this:  

    *  ------------------------------------  
    int timer = 500;
    public void act() 
    {
        timer--;  
        if(timer == 0){
            getWorld().removeObject(this);  
        }  
    }  
    *  -----------------------------------   

and so the final code will look like this:  
  
    *  --------------------------------------
    int timer = 5000;  
    public void act()  
    {  
        timer--;  
        getWorld().removeObject(this);  
    }  
    * -----------------------------------------  

Test for Bomb removing itself after a count of 50:  
1.  Place a Bomb in the world.  Click the Play button.  The Bomb will appear for a short time, then will disappear.

**TRY** changing the timer to change the amount of time the Bomb is there before it disappears.   