Imagine you were creating a game where an elephant travels around a sandy world trampling on rocks.  Each time the elephant hits a rock the rock is vapourised and disappears.  A bee is moving randomly around the world and if the bee hits the elephant, it will sting it and the elephant will die.  The game will end when there are no more rocks left or the bee has stung the elephant 

### The code to end the game is:
<pre>
	Greenfoot.stop();
</pre>

### This needs to be added in two places:

When the bee kills the elephant (this can go in the Bee code)
When the last Rock is destroyed (although this could be done in the Elephant code, it will need to be the world that detects it so putting the code in the world is where we will put it.  Then there is the potential to add other conditions for stopping the game such as timers or scores).

## Bee code:
<pre>
        // if the Bee is in the same space as the elephant, stop the game
        if(isTouching(Elephant.class)){
            Greenfoot.stop();
        } 
</pre>

## World code:

The world will need an act() function so that it can continually monitor the state of the game.  It will repeatedly get a list of all rocks in the world and if the list is empty then it will end the game:
<pre>
    // get a list of all rocks in the world, if this list is empty then no rocks are left and the game can be stopped.
    public void act(){
        if(getObjects(Rock.class).isEmpty()){
            Greenfoot.stop();
        }
    }
</pre>

[Back to contents](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/greenfoot) --|-- [Next tutorial - Timers](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/timers)