# Wombat and fish project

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
Once you have done this, you don't need the wombats.gfar file anymore.  You will have a folder called wombats which contains everything you need.  Delete the file **wombats.gfar**.  

To open the wombats project in the future, open the **project.greenfoot** file in the wombats folder.  
![Scenario folder](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/scenarioFolder.PNG)

# Familiarise yourself with Greenfoot and the Wombats scenario.
**Work through the tutorial** then try this:  
* Add four wombats and ten leaves as shown below. then click Run to run the game:  
![WombatsGame1](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/WombatsGame1.PNG)  
You might end up with less wombats after the leaves have been eaten - this is because one wombat has caught up with another and is on top of it.  

#  Populate the world when it is reset  

When you click on the Reset button, the world remakes itself.  This code sets up the WombatWorld from scratch:

    /**  
     * Create a new world with 8x8 cells and  
     * with a cell size of 60x60 pixels  
     */  
    public WombatWorld()   
    {  
        super(8, 8, 60);          _this makes a new grid with 8 rows and 8 columns_  
        setBackground("cell.jpg");     _this sets the background to the orangey colour_  
    }  

**Can you add and extra line after the setBackground line that will populate the world _(the command to do this is populate()_**

Now when you click Reset, the world will be set up with the right number of cells, the right background and a set of two wombats and six leaves in the positions defined in the populate() method (look at the code to try to get an idea of how this is done).

#  Can you decipher some code?  

1.  In the tutorial you learnt how to run the populate() method to add a set of characters to the world.  You have now learnt how to run this method when the game starts and resets.
 
![World Code](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/WorldCode.PNG)  

Can you change the code in populate() so that when you run it, you will see this:
![New populate](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/WombatsGame1.PNG)

_Remember - right click and then select populate() to run the populate() method._

2.  Now change the way that the wombat acts.

Run populate() to get some wombats and leaves on the game board.  Then click the Run button.  The wombats will move to the edge of the board then turn left.  They get stuck around the edge of the board.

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

**Can you change the code so that the wombat turns left twice?**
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
  
**Can you write a new method below this one that looks very similar but is called turnRight()?  Then change the way the wombat acts so that it now turns right when it hits the edge.**

## Have a go at making your own game - Wombat and fish.

![Wombat and fishes](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/WombatFish.PNG)

When the wombat hits a fish it eats it then turns right.  
It turns right at the edges.  
When it hits the leaf it eats it, and then makes the game stop.  
Hint: _only Greenfoot can stop the game (not an actor or a world) - look in the Help - Greenfoot Class Documentation in the Greenfoot class for the instruction to stop the game_.

**TRY IT OUT**  
  
**THEN**
Add another Actor (an ant) and add a trail of ants to be eaten on the way to the fishes.
Hint: _you can use a loop to add a line of actors.  This code will produce the picture below it.  
  
        int x;  
        int y;  
        for(x=2; x<=5; x++){     //add a line of ants from wombat to first fish  
            addObject(new Ant(), x, 2);  
        }  
        for(y=3; y<=7;y++){     //add a line of ants from first fish to second fish  
            addObject(new Ant(), 6, y);  
        }  
        for(x=3; x<=5;x++){     //add a line of ants along the bottom edge to third fish  
            addObject(new Ant(), x, 7);  
        }      
        for(x=0; x<=1;x++){     //add a line of ants along the bottom edge from third fish to left corner  
            addObject(new Ant(), x, 7);  
        }          

![With first set of ants added](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AntsAdded.PNG)
#  If you have done all this (and the wombat clears all objects on the page before it stops) WELL DONE!  
You can download a working version here:  [wombats](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/wombats.jar)