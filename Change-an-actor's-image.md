# You can change the sprite picture for an actor using the instruction:

 setImage(path/filename);  

You can practice setting an actor's image using some 'worm' pictures that have been prepared for you.  

[Get the pictures here - unzip the folder and copy the images into your Greenfoot scenario folder, in the images folder](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/GreenfootHow-Tos/images.zip)  

Open the editor for your actor.

In the act() method, add the instruction to set the image (see above).  You must specify where the image is in relation to the actor.  Because the code is in the actor, you don't need to put the actor's name in front of setImage() this time.  

e.g.  setImage("images/red-worm-right.png");  

Once the game is running you can add the instruction to change the image wherever it is appropriate.

### TRY THIS

Add an instruction into the act() method for your actor, so that when you click the Play button, the actor change's its image.  How about using "images/red-worm-right.png"?  Reset the game and the worm has the original image, click on Play and the worm's nose and antennae become red.

