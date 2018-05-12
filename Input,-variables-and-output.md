# Input, variables and output

## Introduction:

Almost all computer programs take input, store and process data, and produce output.

### Example:

A calculator program on a mobile phone:

User inputs the number 1, then +, then 2, then =
The program stores the 1 and the 2, processes the answer (adds the two numbers together) and stores the answer
The program outputs 3 (the answer)

### Example Input in Greenfoot

User inputs the left arrow key
The program processes the left arrow key to calculate where to move the actor (one space to the left)
The program outputs the actor in its new position

## Let’s learn a new Greenfoot input

If we want to identify the players in a game, we want to be able to input the player’s name, process it by adding it to the player, and output the name on the game board.

First download, and unzip, this [project called players](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/Coding+Workshop+Files/players.zip).  Save it in the folder where you keep your Greenfoot projects.

The players project has a player object already added.  You will make it ask for the player’s name and then add the player’s name and a score of 0 to the top left corner of the screen.


### How do I ask for the first player’s name?

Add this code to the public Player() method:
<pre>
       playername = Greenfoot.ask("What is your name?");
</pre>
This will ask the user to type the name, it will input the name and it will store it in the variable called playerName.


***
Try it!!

***

### How do I output the name on the player’s picture?

You need to do TWO things:

Create a new image out of the text for the player’s name, set the font size and the text and background colours:
<pre>
        GreenfootImage playerImage = new GreenfootImage(playerName, 16, Color.BLACK, Color.WHITE);
</pre>

THEN set the image for the player to the new playerimage:
<pre>
        setImage(playerImage);
</pre>


***
Try it!!

***

### How do I add the score?

This is a bit more tricky.

We need to join the name and the score together with a : in between to make it readable, like below.

<pre>
	George: 0
</pre>

We will create a new string called playerDetails which is the playerName, a “: “ and the score.

String playerDetails = playerName + ": " + score;
GreenfootImage playerImage = new GreenfootImage(playerDetails, 16, Color.BLACK, Color.WHITE);
       
Replace the previous version with the new version above.


***
Try it!!

Try changing the position of the name on the screen (in PlayerWorld)
Try changing the font size
Try changing the colours
***


### Can I add an image as well as the name?

Yes but you have do write the name in a slightly different way.

First - set the image of the player to whatever you want it to be (let’s make it an elephant)

Now change the code for the player so that it keeps the elephant picture but adds the name and score on top of the picture

You need to REPLACE the line that says this:

<pre>
     GreenfootImage playerImage = new GreenfootImage(playerDetails, 16, Color.BLACK, Color.WHITE);
</pre>

With these lines:

<pre>
      GreenfootImage playerImage = getImage();
      playerImage.setFont(new Font(true, false, 16));  //sets it to bold, not italic, size 16
      playerImage.setColor(Color.RED);   
       playerImage.drawString(playerDetails, 0,20); //writes it 20 pixels down from top of image
</pre>

Now let’s have some fun with the elephant

You already know how to add code to the elephant to make it move with the arrow keys (Check the How To Guide - https://github.com/futureCodersSE/Coding-workshop-resources/wiki/actor-moves-in-direction-of-key-press)

## Make your elephant do this.

When the elephant hits the edge of the screen, add one to its score.

### Try this:

First detect if the elephant is at the edge of the world
If it is then
  Add 1 to its score
  Clear its image
  Redraw the elephant image
  Set the font and colour
  Draw the new name and score
  Set the new image

        if (isAtEdge()) {
               score++;
               String playerDetails = playername + ": " + score;
               GreenfootImage playerImage = getImage();
               playerImage.clear();
               playerImage.drawImage(new GreenfootImage("elephant.png"),0,0);
               playerImage.setFont(new Font(true, false, 16));
               playerImage.setColor(Color.RED);
               playerImage.drawString(playerDetails, 0,20);  
               setImage(playerImage);
        } 

***
Try it out - does the score go up while the elephant is at the edge?
***
