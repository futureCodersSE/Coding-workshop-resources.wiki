# Project - hit the wall
A car is controlled with the A,S,W,Z keys to move left, right, up and down and it moves freely around the world. One of the edges is live (this is selected randomly each time a point is scored.

![Hit the Wall game](https://s3.eu-west-2.amazonaws.com/fc-workshop-resources/Greenfoot+Workshops/HitTheWall.PNG )

## Project brief
The picture above is an idea.  Your game will have a car which will start in the middle of the game board..

* The world is call HitTheWall
* The car is controlled by the player (W, Z, A, S)
* A wall is selected at random and its position is stored in a class variable in the world

## Setting up the game
* Create a new Greenfoot Java scenario called HitTheWall.
* Change the name of MyWorld to HitTheWall (you will need to change 4 occurrences of MyWorld)
* Set the background image for HitTheWall to granite-light.jpg
* Add a new sub-class called Car and set its image to car01.png
* Add code in the car’s act function to make it move up, down, left and right using the keys W, Z, A and S

### Test that this works.

***

## Add code to the world so that it generates a random number to indicate which wall is active

There are four parts to this:

**First** - set up some values to represent the walls as numbers.  These are constant numbers which will represent the four walls.  Add these to the top of your code, just under the class name

<pre>
public class HitTheWall extends World
{
    static final int TOP = 0;
    static final int RIGHT = 1;
    static final int BOTTOM = 2;
    static final int LEFT = 3;
</pre>
**Second** - add a variable to hold the value of the current active wall - add this underneath the wall numbers:
<pre>
    static final int TOP = 0;
    static final int RIGHT = 1;
    static final int BOTTOM = 2;
    static final int LEFT = 3;
    int activeWall = 0;
</pre>
**Third** - add a function that will generate a random number between 0 and 3 to store in activeWall and so record which is the active wall.  Add this below the HitTheWall(){} function
<pre>
    public HitTheWall()
    {    
        // Create a new world with 600x400 cells with a cell size of 1x1 pixels.
        super(600, 400, 1); 
        addObject(new Car(), 300, 200);
    }


    public void resetActiveWall(){
        //get a random number between 0 and 3 and store this in activeWall
        //0 represents TOP, 1 represents RIGHT, 2 represents BOTTOM and 3 represents LEFT
        int currWall = activeWall;
        while(currWall == activeWall){
            activeWall = Greenfoot.getRandomNumber(4);
        }    
    }
</pre>
**Fourth** - add an instruction in the HitTheWall() function to reset the active wall when the game starts.
<pre>
    public HitTheWall()
    {    
        // Create a new world with 600x400 cells with a cell size of 1x1 pixels.
        super(600, 400, 1); 
        addObject(new Car(), 300, 200);
        resetActiveWall();
    }
</pre>
### Test that this works.

***

## Add code to show some text when your car hits an active wall

Add some code that will allow the car to detect that it is at the edge of the world and then to show some text (we will replace this when you add the scoring system)
<pre>
            if(isAtEdge()){
		getWorld().showText(“Hit the edge”, 50, 50);
            }
</pre>

***

## Add code to detect if the car has hit the active wall and to show the text only if this is the active wall.
There are two parts to this:

**First** - add a function to the HitTheWall class to show text that says which wall was hit
<pre>
    public void updateWallsHit(int x, int y){
        if(activeWall == TOP && y >=0){
            showText("TOP wall hit”, 50, 50);
        }
        if(activeWall == RIGHT && x >= 599){
            showText("RIGHT wall hit”, 50, 50);
        }
        if(activeWall == BOTTOM && y >= 399){
            showText("BOTTOM wall hit”, 50, 50);
        }
        if(activeWall == LEFT && x <= 0){
            showText("LEFT wall hit”, 50, 50);
        }
     }
</pre>
**Second** - add code to get the Car class to run this function when it hits an edge
<pre>
    // ask the world to run the updateWallsHit function
    //give it the current x and y position of the car
                HitTheWall gameWorld = (HitTheWall)getWorld();
                gameWorld.updateWallsHit(getX(), getY());
</pre>

### Test that this works.

***

## Add code to reset the active wall when the car has hit the current active wall.

Think about WHERE this code needs to go (HitTheWall or Car) and at what point (when it has hit an edge?)

_Remember_: the function to reset the active wall is called resetActiveWall.  This should ONLY be done when the car has actually hit the active wall and so may need to be added once for each wall it might have hit.


***

## Let’s move the car back to the middle when it has hit a wall.

**_Questions_**:
Which class updates the walls hit after checking that the car has actually hit the active wall?  
Can you add a variable to this class to store the car so that its value can be changed?
<pre>
		Add a car variable to the top of the class (under the activeWall variable).
			Car car;
</pre>
Change the way that the car is added to the world:
<pre>
		Change addObject(new Car(), 300, 200); to

		addObject(car, 300, 200);
</pre>

***

Add code to set the location of the car back to 300, 200.  Add this to the updateWallsHit function:
<pre>
        if(activeWall == TOP && y >=0){
            wallsHit = wallsHit + 1;
            showText("Walls hit " + wallsHit, 50, 50);
            car.setLocation(300, 200);
            resetActiveWall();
        }
        if(activeWall == RIGHT && x >= 599){
            wallsHit = wallsHit + 1;
            showText("Walls hit " + wallsHit, 50, 50);
            car.setLocation(300, 200);
            resetActiveWall();
        }
        if(activeWall == BOTTOM && y >= 399){
            wallsHit = wallsHit + 1;
            showText("Walls hit " + wallsHit, 50, 50);
             car.setLocation(300, 200);
            resetActiveWall();
        }
        if(activeWall == LEFT && x <= 0){
            wallsHit = wallsHit + 1;
            showText("Walls hit " + wallsHit, 50, 50);
            car.setLocation(300, 200);
            resetActiveWall();
        }
</pre>

***

# CHALLENGE

Have a go at the [Scores tutorial](scores).

Can you add a score to your HitTheWall game so that each time an active wall is hit, the score goes up by 1.
