# Sharks and fishes project

To complete this project you will need to have Greenfoot installed on your computer and you will follow the first tutorial on the Greenfoot site.

* Download Greenfoot from [here: ](https://www.greenfoot.org/download) and follow the instructions.
* Open the tutorial page [Tutorial 1: Interacting with Greenfoot](https://www.greenfoot.org/doc/tut-1)
* You will be asked to download the Wombats scenario.  A _scenario_ is a Greenfoot program and you will download the folder containing all the files you need to make this program.
* Make a folder to store your scenarios in.  Make sure this is somewhere you can find it.  Your Documents folder might be a good place.
![Scenarios Folder](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/Scenarios+Folder.PNG)
* Move the Wombats scenario to your Scenarios Folder and open it.  
![Wombats.gFar](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/WombatsScenario.PNG)  
(you might see a message saying that the versions do not match and you need to update the code.  Click 'Yes, update my code'.  
![UpdateCode](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/UpdateVersion.PNG)  
You might also be asked to allow it through the firewall and you will need to allow access.  

# Familiarise yourself with Greenfoot and the Wombats scenario.
Work through the tutorial then try this:  
* Add four wombats and ten leaves on the right hand side as shown below:  
![WombatsGame1](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/WombatsGame1.PNG)  
You might end up with less wombats after the leaves have been eaten - this is because one wombat has caught up with another and is on top of it.  

#  Can you decipher some code?  

1.  In the tutorial you learnt how to run the populate() method to add a set of characters to the world.  
 
![World Code](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/WorldCode.PNG)  

Can you change the code in populate() so that when you run it, you will see this:
![New World Code](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/NewWorldCode.PNG)

_Remember - right click and then select populate() to run the populate() method._

2.  Now change the way that the wombat acts.

Run populate() to get some wombats and leaves on the game board.  Then click the Act button.  The wombats will move to the edge of the board then turn left.  They get stuck around the edge of the board.

Let's change the code so that they turn back  (so if the wombat was going right and hits the edge it will turn round and go left.  Then when it hits the other edge it will turn round and go right.

Have a look at the code in the wombat.  The Act() method describes how the wombat will act.

    public void act()  
    {  
        if(foundLeaf()) {  
            eatLeaf();  
        }  
        else if(canMove()) {  
            move();  
        }  
        else {  
            turnLeft();  
        }  
    }  

Can you change the code so that the wombat turns left twice?
Try it out.

3.  Have a look at the code that turns the wombat left (it is called turnLeft())

 /**
     * Turns towards the left.
     */
    public void turnLeft()
    {
        switch(direction) {
            case SOUTH :
                setDirection(EAST);
                break;
            case EAST :
                setDirection(NORTH);
                break;
            case NORTH :
                setDirection(WEST);
                break;
            case WEST :
                setDirection(SOUTH);
                break;
        }
    }

Can you write a new method below this one that looks very similar but is called turnRight()?  Then change the way the wombat acts so that it now turns right when it hits the edge.

## Have a go at making your own game - Wombats and fishes.

![Wombat and fishes](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/WombatFish.PNG)

When the wombat hits a fish it eats it then turns right.  It turns right at the edges.  When it hits the leaf it eats it, turns right round (360 degrees) and then makes the game stop (this is the instruction to stop the game - Greenfoot.stop())

Add another character (an ant) and add a trail of ants to be eaten on the way to the fishes.

#  If you have done all this (and the wombat clears all objects on the page before it stops) WELL DONE!