# How to add a new actor, e.g. a Shamrock, and create a wall of Shamrocks on the game board.

For this you will need to write some code in your world class, to add a wall of shamrocks.  

### Add wall code

To add a line of objects, all the same.  You should use a LOOP.  This will repeat an instruction a set number of times, often with something changing each time.  

For this exercise we are going to write a LOOP to add Shamrocks at a set of co-ordinates where the first co-ordinate (the x co-ordinate) is always the same but the second co-ordinate (the y co-ordinate) changes by 10 each time.  

Do do this we use a for() loop and we tell it to start y at 0, keep looping until y gets to 300 and add 10 onto y each time:  
<pre>
        //create a loop to add a vertical wall of Shamrocks from the top to 300 down   
        for(int y = 0; y < 300; y=y+10){  
            addObject(new Shamrock(), 500, y);  
        }  
</pre>
### Now try a horizontal wall starting 50 across and ending 300 across, and at 250 down   

Do do this we use a for() look again and we tell it to start x at 50, keep looping until x gets to 300 and add 10 onto x each time.  
<pre>
        //create a loop to add a horizontal wall of Shamrocks
        for(int x=50; x < 300; x=x+10){
            addObject(new Shamrock(), x, 250);
        }
</pre>  

[Back to contents](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/greenfoot) --|-- [Next tutorial - Collision detection and sounds](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/add-collision-detection-and-sounds)