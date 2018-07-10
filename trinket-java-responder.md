# Make a Heads or Tails Alexa Skill prototype using Trinket

![Trinket](https://s3.eu-west-2.amazonaws.com/fc-workshop-resources/Alexa-Skills-Workshops/HeadsOrTailsTrinket.PNG)  

All the code you need to make your Alexa skill work will go into the Responder class.  You will not need to change any code in the AlexaSkill class.  This emulates the way that the Eclipse project works - there is no need to change any code in the Speechlet class when you create your skill code.  

## Access the Trinket 
(an interactive example of the java code that you can edit and test before copying it into your java project for your skill).   [Trinket](https://trinket.io/java/124ee506c9)


### First, let’s get the Responder to return the right welcome message:  

Find the getWelcomeMessage() code:  
<pre>
	public String getWelcomeMessage() {
    		return "";
	}
</pre>
and get it to return the message:  “Play the heads and tails game.  You can say headsIntent, tailsIntent or stopIntent”.  

The Responder will create all messages to be spoken by Alexa in your skill and the emulator or Speechlet will deal with actually speaking the messages.   

### Next, we need to add code to TWO functions:  

_public String getIntentMessage(String intentName)_ which is given the intentName and will return the message to match that intentName.  

_public boolean getResponseStatus(String intentName)_ which is given the intentName and will return whether the response should be an INTERIM or a FINAL response.  
  

Each function needs to know the intentName and will return the right message or status for that intentName.  

Add the code to deliver the right message for the headsIntent and tailsIntent  

For this we need an if statement  
<pre>
        if(intentName.equals("headsIntent ")) {

	}
	else if(intentName.equals("tailsIntent")) {

	}
</pre>
Let’s start with  getIntentMessage(String intentName)  

There is a variable to hold the responseMessage.  You can set the value of that variable in your if statement  

_String responseMessage = “”;_  

Then let’s fill in the if statement to set the correct responseMessage for each intent and a catch all responseMessage if no intent is recognised:  
<pre>
        if(intentName.equals("headsIntent")) {
		responseMessage = “You chose heads”;
        }
        else if(intentName.equals("tailsIntent")) {
    		responseMessage = “You chose tails”;
    	}
</pre>

Finally, you need to return the responseMessage to the Alexa skill so that it can get Alexa to say the message.  This code is also already there:  
<pre>
	return responseMessage;
</pre>  

### Now let’s work on getResponseStatus(String intentName)

Again, for each intent we need to return whether a further response is needed or not.  FINAL means that no further response is needed.  INTERIM means that there will be a further exchange.  

FINAL and INTERIM are already defined for you.  FINAL is true and INTERIM is false.  Find these at the top of the Responder.  
<pre>
	private final boolean FINAL = true;
	private final boolean INTERIM = false;
</pre>
Then we need an if statement in the getResponseStatus() function:  

The code will set the response to INTERIM unless you tell it otherwise.  So for now you can leave it as it is.  

**ONCE YOU HAVE ADDED THE INTENTS TO getIntentMessage() TRY RUNNING IT.**   

### Add the stopIntent  

Add an else if to the getIntentMessage() function for the stopIntent (the bit in bold and italic is the bit you need to add, the rest should be there already:  
<pre>
      if(intentName.equals("headsIntent")) {
	    responseMessage = “You chose heads”;
      }
      else if(intentName.equals("tailsIntent")) {
	    responseMessage = “You chose tails”;
      }
      else if(intentName.equals("stopIntent")) {
	    responseMessage = “Thanks for playing”;
      }
</pre>  

**TRY IT OUT**  


### Ending the game

When the stopIntent is received, this should be the end of the game.  SO get the responseStatus to be FINAL  

Add this to the getResponseStatus() function:  
<pre>
	public boolean getResponseStatus(String intentName) {
		boolean status = INTERIM;
		if(intentName.equals("stopIntent")){
		  status = FINAL;
		}
	}
</pre>

Now all intents other than stopIntent will wait for more input but the stopIntent will end the game.  

### Add the game logic

The way that this game will work is as follows:  

Create a random number generator (this has been done for you and is on line 10).  
Each time an intent is received by the getIntentMessage() function, generate a new random number between 0 and 100.  
If the number is 50 or over, it is heads  
If the number is under 50 it is tails  
Set the correct message for the intent (if headsIntent then if it is heads, say “Well done.  Guess again or say stopIntent”.  If it is tails, say “Bad luck.  Guess again or say stopIntent”).  

Add the code to generate the random number and replace the code that sets the responseMessage for the headsIntent as follows:  
<pre>
		int randomNumber = randomNumGenerator.nextInt(100);
		if(intentName.equals("headsIntent")){
		    if(randomNumber > 50){
		        responseMessage = "It's heads.  Well done.  Guess again or say stopIntent";
		    }
		    else{
		        responseMessage = "It's tails.  Bad luck.  Guess again or say stopIntent";
		    }
		}
</pre>

**TRY IT OUT**

### Now add some similar code to the tailsIntent.

## Your game should now be working.
![Trinket](https://s3.eu-west-2.amazonaws.com/fc-workshop-resources/Alexa-Skills-Workshops/HeadsOrTailsTrinket.PNG)