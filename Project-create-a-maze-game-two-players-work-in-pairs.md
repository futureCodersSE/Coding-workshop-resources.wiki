# Project:  create a maze game   two players   work in pairs
# Get into groups of 2  

To start with you should work individually.  Each of you should create the following game:

The world is called WormMaze  
There are two actors, a worm and a shamrock    

## Coder 1:

Your worm actor will be called GreenWorm.
Your worm will move when an arrow key has been pressed  
* up - the worm moves up and its image is set to green-worm-up.png
* down - the worm moves down and its image is set to green-worm-down.png  
* left - the worm moves left and its image is set to green-worm-left.png  
* right - the worm moves right and its image is set to green-worm-right.png  
You will add two walls:  
* one wall is vertical and runs from (110, 0) to (110, 320)  
* one wall is horizontal and runs from (110, 320) to (300, 320)  
The worm will not walk into a wall (only move if there is no wall in the space you want to move into - use the instruction if(getOneObjectAtOffset(0,1,Shamrock.class) == null){

## Coder 2:

Your worm actor will be called RedWorm.
Your worm will move when A,S,D,W has been pressed  
* W- the worm moves up and its image is set to green-worm-up.png
* S- the worm moves down and its image is set to green-worm-down.png  
* A - the worm moves left and its image is set to green-worm-left.png  
* D- the worm moves right and its image is set to green-worm-right.png  
You will add two walls:  
* one wall is vertical and runs from (490, 80) to (490, 400)  
* one wall is horizontal and runs from (300, 80) to (490, 80)  

## Both coders

When both worms are working correctly and you have tested  them thoroughly, combine both into the same game.  You should work together to add the red worm to the green worm game.  

Test that both worms move (as a two player game).

THEN add some code to get the red worm to destroy the green worm if it catches it.

##  Gamify  

Add a new actor, an apple, in the middle of the game board.  The first worm to eat the apple is the winner.  

## Further challenge  

There is an instruction in the world that can set the order in which actors act.  This could mean that one actor will destroy another actor first if they meet.  It just lists the classes in the order they should act.    

This instruction is written:  getWorld().setActOrder(RedWorm.class, GreenWorm.class);  if you want the RedWorm to eat the GreenWorm.  Could you use this when a worm eats the apple to get it to set itself as the first in the list of classes to act?
