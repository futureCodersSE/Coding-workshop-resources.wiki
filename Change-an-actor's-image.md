# You can change the sprite picture for an actor using the instruction:

 setImage(path/filename);  

You can practice setting an actor's image using some 'worm' pictures that have been prepared for you.  

[Get the pictures here - unzip the folder and copy the images into your Greenfoot scenario folder, in the images folder](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/GreenfootHow-Tos/images.zip)  

Open the editor for your actor.

In the act() method, add the instruction to set the image (see above).  You must specify where the image is in relation to the actor.  Because the code is in the actor, you don't need to put the actor's name in front of setImage() this time.  

e.g.  setImage("images/red-worm-right.png");  

Once the game is running you can add the instruction to change the image wherever it is appropriate.

## Moving an actor with a set of images for direction  

If you have a set of images to indicate direction then you will not want to rotate the actor to go in different directions.  So, instead of using setRotation() and move() you will use setLocation().  You will need to check where the actor is now, then set it's location to the next place it wants to get to:  



### TRY THIS

Add an instruction into the act() method for your actor, so that when you click the Play button, the actor change's its image.  How about using "images/red-worm-right.png"?  Reset the game and the worm has the original image, click on Play and the worm's nose and antennae become red.

    public void act()   
    {  
        //get where the actor is now  
        int x = getX();  
        int y = getY();  
          
        //for the keypress, change the actor's image  
        //check that there isn't an obstacle where the actor wants to move to  
        //if no obstacle, set a new location 10 places in the required direction  
        if(Greenfoot.isKeyDown("up")){  
            setImage("images/red-worm-up.png");  
            setLocation(x, y-10);  
        }  
        else if(Greenfoot.isKeyDown("down")){  
            setImage("images/red-worm-down.png");  
            setLocation(x, y+10);  
        }  

**If you need to find out if there is an obstacle (Shamrock or other) you can replace setLocation(x-10, y) with this code (you will need to adjust it for each direction):**

            if(getOneObjectAtOffset(-10,0,Shamrock.class) == null){  
                setLocation(x-10, y);  
            }   