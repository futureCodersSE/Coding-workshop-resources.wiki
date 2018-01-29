## Before you start you should know:
* how to open a scenario
* how to run a scenario
* how to add actors to the world at given co-ordinates
* *how to create a new type of actor*
* *how to tell an actor to turnLeft() and turnRight() using NORTH, SOUTH, EAST, WEST directions*
* how to stop a Greenfoot game (using Greenfoot.stop())
* how to access the Greenfoot documentation to get help

*Items in italic are not specifically used here but you should have covered them in the last project*  

## Learn how to use keys to move an actor in the world

* Open the tutorial page [Tutorial 2:  Movement and key control](https://www.greenfoot.org/doc/tut-2)
* You will be asked to download the Crabs scenario.  (***Reminder:** A _scenario_ is a Greenfoot program and you will download the folder containing all the files you need to make this program*).  
* Store the modern_crab scenario in the same folder as you put the Wombats scenario. (***Reminder:** This could be in your Documents folder*).  
![Scenarios Folder](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/Scenarios+Folder.PNG)
* Unzip the modern_crab scenario, it will be ready to use.  

In Greenfoot, select Open... from the Scenario menu.  You might be asked to update the code (as you were for the wombats scenario), click yes to update your code.

### Follow the tutorial

Work through the tutorial to the end.  Before you go to the next tutorial have a go at this project:

# Space rocks game project

You are going to make a game that has a rocket called 'Crab' which you can control to explore space.  You can turn the Crab rocket left and right and it will float around space.  A set of space rocks are dotted around in space.  

![Space Rocks Game](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/SpaceRocks.png)
When the Crab rocket hits a rock it destroys it (eats it).  The aim of the game is to remove all rocks from space.  When the last rock is removed then the game stops.  The code for this is:  

 if(getWorld().numberOfObjects() == 1){  
     Greenfoot.stop();  
 }  

Add it to the end of the act() method.


