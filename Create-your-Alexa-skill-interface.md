# Make the Alexa Skill using the AWS Developer skill interface  

For this you need a Developer Account using the same credentials as your Amazon account.  

* Developer account sign in  (developer.amazon.com/signin)  
* Login and create a new skill (Developer Console --> Alexa --> Alexa Skills Kit Get Started --> Create skill!

[Developer Console](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/AlexaSkillDeveloperConsole.PNG)  

## Add general Skill Information:
Change the language to English (UK)  
Name the skill *DemoAlexa* (this is the skill name)  
Add the **invocation name** for your skill *future coders demo* This will mean that to run it you can say "Alexa ask future coders demo"  
Click Save Model.  

## Add intents and sample utterances:  
Each time you want something to be said to Alexa, you will need to warn Alexa to expect it.  To do this you will create an *intent* and some *sample utterances* for that intent.  

This skill will work as follows:  
You say *Alexa ask future coders demo*  (this is the invocation name)  
Alexa says *Welcome to the demo Alexa skill by futureCoders*  (you will write a Java Lambda function to get Alexa to say this and to wait for a response - an intent we will call HelloIntent)    
You say *Greet me*  (this is a sample utterance for the HelloIntent)  
Alexa says *replace this with your own message*  (you will change this in the Java Lambda function)  

### Add intents  

Add a new intent called HelloIntent


### Add the sample utterances

We will add four sample utterances.  When Alexa has said the welcome message she will wait for you to say one of the sample utterances for an intent.  To ask Alexa to greet you, you might say "greet me" or "tell me hello" or "say hi" or "say hello".  These are sample utterances for the HelloIntent.  

### Skip the interfaces for now

Later on you will learn to use interfaces but there won't be any need for them yet

### Set the Endpoint

This will eventually be the ID of the lambda function you will write to run the skill.  You will need to leave this blank for now.

## Click the BUILD MODEL to build the skill voice interface.  

**You have now reached the end of what you can do until you have made the Lambda.**

Before you do this, find the skill ID for your skill.  It will look something like the one below.  You will need this later when you need to add it to your java code for the Lambda function.  Get familiar with it now.  

![Skill ID](https://s3.eu-west-2.amazonaws.com/fc-workshop-resources/Alexa-Skills-Workshops/SkillID.PNG)