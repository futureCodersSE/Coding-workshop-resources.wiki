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
6. 