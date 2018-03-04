# Create a new scenario and a completely new Actor with its own image.

1. Close all open scenarios and create a new scenario:  
  
* Go to the Scenario menu and choose New Java Scenario...  
  
2. Open the World and change the name of the world to something that describes your game:

![New world code](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/GreenfootHow-Tos/NewWorld.PNG)

3.  Compile your new world to check that it works  
  
4.  Create a new Actor without an image  

* Right click on the Actor box and select New Subclas* s...  
* Select the Image Category that most closely describes the sort of Actor you are making (is it an animal, some transport, * etc)  
* Select *Unspecified* as the Library image  
* Give it a name (e.g. space* man)  
* Click OK.  

![Create a new actor](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/GreenfootHow-Tos/NewActor.PNG)

5.  Add one Actor to the world  
* Open your new world (e.g. SpaceWorld) in the editor  
* Find the line: super(600, 400, 1);  
* Beneath this line, add the instruction to add your new actor to the world.  As the world is 600 wide and 400 high, if we add the new actor at 300, 200 then it should be in the middle of the screen.  

        Spaceman spaceman = new Spaceman();  
        addObject(spaceman, 300, 200);  

As it has no image, it will be a *green foot*.  

![New scenario](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/GreenfootHow-Tos/newScenario.PNG)  

### To give your actor a set of *costumes* - see the How To Guide on [changing an actor's image.](change-an-actor-image)  