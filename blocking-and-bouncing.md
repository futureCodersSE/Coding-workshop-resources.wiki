# Blocking and bouncing

## Prepare for this tutorial:

* Create a new Java scenario
* Add two Actor sub-classes:  Lizard and Rock
* Add code to the MyWorld class constructor to match the code below (code in bold is new):
<pre>
    public MyWorld()
    {    
        // Create a new world with 600x400 cells with a cell size of 1x1 pixels.
        super(600, 400, 1);
        for(int i=0; i<10;i++){
            addObject(new Rock(), Greenfoot.getRandomNumber(600), Greenfoot.getRandomNumber(400));
        }
        addObject(new Lizard(), 300, 200);
    }
</pre>
The game will look something like the image below but the rocks will be added in random locations and so it will look different each time you reset.  

![Blocking and bouncing](https://s3.eu-west-2.amazonaws.com/fc-workshop-resources/Greenfoot+Workshops/Blocking+and+Bouncing.PNG)

## Get the Lizard to move

Add code to the Lizard’s act function to get it to move continuously and turn with the arrow keys:
<pre>
    public void act() 
    {
        //get the Lizard's current location, x, y
        int x = getX();
        int y = getY();

        //set the Lizard's rotation to match the key pressed
        if(Greenfoot.isKeyDown("up")){
            setRotation(270);
        }
        else if(Greenfoot.isKeyDown("down")){
            setRotation(90);            
        }
        else if(Greenfoot.isKeyDown("left")){
            setRotation(180);           
        }
        else if(Greenfoot.isKeyDown("right")){
            setRotation(0);            
        }
        
        //continuous movement - move each time the lizard acts 
        move(1);
    }    
</pre>
**TEST THAT THIS WORKS** - when you run the game, the lizard will start to move.  Each time you press an arrow key, the lizard will turn in that direction and continue to move.  All actors a pre-programmed to stop at the edge.  The lizard will move through rocks.

## Blocking

Now let’s get the lizard to stop when it hits a rock, the rock will block the lizard’s path.

### How we do this:

Before the lizard moves it will look at the place in front of it and will _only move if there is nothing there_.  

The place in front will depend on which way the lizard is travelling (its rotation).  

* If the rotation is 0 then the place in front is at an offset of 1 in the x-direction and 0 in the y-direction.  
* If the rotation is 90 then the place in front is at an offset of 1 in the y-direction and 0 in the x-direction.  
* If the rotation is 180 then the place in front is at an offset of -1 in the x-direction and 0 in the y-direction.  
* If the rotation is 270 then the place in front is at an offset of 0 in the x-direction and -1 in the y-direction.

### Here is some code to get you started:

Find the instruction move(1); in the lizard’s act() function.

Replace the move(1) instruction with the following code:
<pre>
        //move continuously but only if there isn't a rock in front of lizard
        int rotation = getRotation();
        int offsetX = 0;
        int offsetY = 0;
        if(rotation == 0){
            offsetX = 1;
        }
        else if(rotation == 180){
            offsetX = -1;
        }
        if(getOneObjectAtOffset(offsetX, offsetY, Rock.class) == null){
            move(1);
        }
</pre>  
**Get this working** (the lizard will stop if it hits a rock to its right or left).  

### Now add the code to get the lizard to stop if it hits a rock above or below.

**Tip**:  if you want the lizard to stop a bit further away from the rock you can just make the offset a bit bigger (try 10 or 25).

## Bouncing

A simple mechanism for bouncing is to get the actor to turn 180 degrees if it hits an object.

You can do this easily by giving your lizard an alternative to moving.  It will either move(1) or will turn 180 degrees.

For this you will just need to add an ‘else’ part to the instruction that says:
<pre>
        if(getOneObjectAtOffset(offsetX, offsetY, Rock.class) == null){
            move(1);
        }
</pre>

The instruction will now look like this:
<pre>
        if(getOneObjectAtOffset(offsetX, offsetY, Rock.class) == null){
            move(1);
        }
       else{
           turn(180);
        }
</pre>  

Once you are happy with this, have a go at the [Bumper Cars Project](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/bumper-cars-project)
