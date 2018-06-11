# Let's make a skill called Look After Me
The invocation name will also be Look after me

## First create the skill in Storyline.  

This will help you to test it out quickly to see how you want it to work and you can make a relatively simple skill.  Later, when we add processing to the skill, Java will allow you to do this more effectively.

Here is a picture of the skill:  

![Storyline version](https://s3.eu-west-2.amazonaws.com/fc-workshop-resources/Alexa-Skills-Workshops/LookAfterMe.PNG)  

Alexa says:  How are you feeling today?  
You say:  Great  
Alexa says: That is fantastic. <break time='0.2s' /> Have a great day.  

Alexa says:  How are you feeling today?  
You say:  Okay
Alexa says: Let's hope that the day gets better for you. <break time='0.2s' /> Have a good day.  

Alexa says:  How are you feeling today?  
You say:  Not so good
Alexa says: I am sorry to hear that <break time='0.2s' /> I hope the day gets better for you.

##  List the intents for this skill
 
These will be the three things that the user might say, great, okay or not so good.  Give each intent a name such as:  

greatIntent  
okayIntent  
notSoGoodIntent  

##  Think of some samples utterances for each intent

Think of three different ways that someone might say great (e.g. "great", "feeling great thanks", "I feel great")  

Do the same for the other two intents.  

## You are now ready to create your skill in the AWS interface, and a lambda function.

1. Login to your developer account and create a new custom skill  
2. Build the model with the information given above  
3. Note the skill ID ready to add it to your lambda, java function.
4. You are going to copy code from the example lambda that you made when learning to create a skill.    
5. Open Eclipse and, from the AWS menu, select new AWS Lambda Java Project.  
<pre>
            Project name: LookAfterMe  
            Class name: LookAfterMeSpeechletRequestStreamHandler  
            Input type: Custom  
            --Everything else should be left the same--
</pre>
6. You will need to change the code to the right format and so you should copy the code from the SpeechletStreamHandler for your DemoAlexa app and change all occurrence of DemoAlexaSpeechlet to LookAfterMeSpeechlet. (There will be two of these).
7. Create a new class and call it LookAfterMeSpeechlet.  Again, copy the code from the DemoAlexa project and change DemoAlexaSpeechlet to LookAfterMeSpeechlet.  
8. Now you can add your intents into the onIntent function:
<pre>
        // deal with all the possible intents
        if (intentName.equals("greatIntent")) {
            return greatResponse();
        }
        else if (intentName.equals("okayIntent")) {
                return okayResponse();
        }
        else if (intentName.equals("notSoGreatIntent")) {
            return notSoGreatResponse();
        else {
            return unknownCommandResponse();
        }
</pre>
9. Edit the message for the Welcome response.
10. For each intent, add a response (use the helloResponse from the DemoAlexa app as a guide but remove this from the code before you upload).
11. You will notice that there is a lot of red underlining.  This is because Java uses libraries for a lot of code (so that it doesn't have to be built in).  If the link to the library is missing then it won't be able to interpret some instructions and will underline them in red.
12.  You will need to add dependencies to the pom.xml file to point to where the Alexa instructions are kept.  Right click on pom.xml in the package explorer.  Select Open with... and Text editor.  It will open a new tab with the code in.
You will add the Alexa Skills kit dependency:  
<pre>
    <dependency>
    	<groupId>com.amazon.alexa</groupId>
    	<artifactId>alexa-skills-kit</artifactId>
    	<version>1.2</version>
    </dependency>
</pre>  

Have a look at the pom.xml file in the DemoAlexa app to get an idea of where to put this code (it goes at the bottom of the dependencies list).  Once you have done this, all red underlining should disappear.

## Finally

Add the skill ID to your SpeechletStreamHandler class.  Upload the lambda to AWS.

Add the ARN for your lambda to the endpoint section of your skill.  TEST