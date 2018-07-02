# Project - Create a new ‘natural’ world with some ants, rocks, flowers, bees and a tree
## Steps:
* Create a new world - call it NaturalWorld
* Create an ant actor - call it Ant and select an ant image for it
* Create a rock actor - call it Rock and select a rock image for it
* Create a flower actor - call it Flower and select a flower image for it
* Create a bee actor - call it Bee and select a bee image for it
* Create a tree actor - call it Tree and select a tree image for it
* Place the actors in the world (add code to the world)
* Set the background image


![Greenfoot classes](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/ChangeTheWorld.PNG)

## Create a new world - call it NaturalWorld
There is already a world created and it is called MyWorld.  You can change its name to NaturalWorld by changing its code.  Double-click on MyWorld and this will open the code editor

You will see the word MyWorld in there **FOUR **times.  To change the name to NaturalWorld you will need to change all four occurrences of MyWorld to NaturalWorld.

Worlds and Actors are Java CLASSES.  The rule is that class names always start with a capital letter and can’t have spaces, so you call the world **N**aturalWorld rather than naturalWorld and the capital **W** makes it easier to read as two words.

Change it to look like this:

![NaturalWorld code](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/NaturalWorldCode.PNG)

All the code for setting up the game world goes in the **CONSTRUCTOR**.  The line in _italics _is a **COMMENT **and helps you to understand what the following line of code does.

 public MyWorld()
    {    
        // Create a new world with 600x400 cells with a cell size of 1x1 pixels.
        super(600, 400, 1); 
    }



Create an ant actor - call it Ant and select an ant image for it

![Add an ant](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/AddAnAnt.PNG) 

An ant will be a **sub-class** of Actor.  This means that it will be able to do all the Actor stuff but you can add whatever code you want to make it act as an ant.

* Right-click on Actor
* Select New Sub-class…
* Find a picture of an ant (in animals) to set its image from the start
* Type the name of the new actor - Ant
* Click on OK

![Add new sub-class](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/NewSubClass.PNG)

## Create the other actors
You can add the rock, flower, bee and tree in the same way.

![New actors added](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/ActorsGallery.PNG)

## Now place the actors in the world
This is done BY THE WORLD when the game loads.

So…. you add the code to the world and you do it like this - add the new line in the constructor:
<pre>
 public NaturalWorld()
    {    
        // Create a new world with 600x400 cells with a cell size of 1x1 pixels.
        super(600, 400, 1); 
       // Add new objects to the game world at given coordinates, e.g. 300, 200 is in the middle
        **addObject(new Ant(), 300,200);**
    }
</pre>
Add 1 ant, 10 rocks, 1 bee, 6 flowers and 1 tree

## Final thing to set up
Let’s change the background image of the world to a sandy image.

* Right-click on NaturalWorld
* Set image
* Select sand from the background images

![Populated world](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/PopulatedWorld.PNG )

## Make your own game world

Add more of these objects, remove some, add new objects, delete objects.
Create the world code that sets the game world up as you want it.

[Back to contents](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/greenfoot) --|-- [Next tutorial - movement, direction and random turning](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/movement,-direction-and-random-turning)