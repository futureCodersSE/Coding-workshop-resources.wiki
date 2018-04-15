# Create a score object

Add a new actor:
* Right-click on Actor and select New Subclass..
* Class name will be Score
* Don’t select an image - you will write some code to do this.

Open the editor for the Score class and add the code shown below just above the Act() method.

Add a variable to hold the current score, set it to 0:   
  int score = 0;

Add a constructor for the Score:  
public Score(){  

}  

Inside the { } for the costructor, add the code to set the image to a text Greenfoot image:

public Score(){  
        GreenfootImage scoreImage = new GreenfootImage(Integer.toString(score)., 60, Color.RED, Color.WHITE, Color.RED);  
        setImage(scoreImage);  
}  

The final result will look like this:

***
public class Score extends Actor
{
    int score = 0;
    public Score(){
        GreenfootImage scoreImage = new GreenfootImage(Integer.toString(score), 60, Color.RED, Color.WHITE, Color.RED);
        setImage(scoreImage);
        
    }
    /**
     * Act - do whatever the Score wants to do. This method is called whenever
     * the 'Act' or 'Run' button gets pressed in the environment.
     */
    public void act() 
    {
        //Add your code here
    }    
}
***