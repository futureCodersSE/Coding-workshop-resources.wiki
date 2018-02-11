# Make the Alexa Skill using the AWS Developer skill interface  

For this you need a Developer Account using the same credentials as your Amazon account.  

* Developer account sign in  (developer.amazon.com/signin)  
* Login and create a new skill (Developer Console --> Alexa --> Alexa Skills Kit Get Started --> Add a new skill!

[Developer Console](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/AlexaSkillDeveloperConsole.PNG)  

## Add general Skill Information:
Change the language to English (UK)  
Name the skill *HelloThere* (this is the app name)  
Add the invocation name for your skill *greet me with hello* This will mean that to run it you can say "Alexa greet me with hello"  
Click Save to create the skill.  

## Add intents and sample utterances:  
Each time you want something to be said to Alexa, you will need to warn Alexa to expect it.  To do this you will create an *intent* and some *sample utterances* for that intent.  

This skill will work as follows:  
You say *Alexa greet me with hello*  (this is the invocation name)  
Alexa says *Hello there, are you well?*  (you will write a Java Lambda function to get Alexa to say this and to wait for a response - an intent we will call WellIntent)    
You say *Yes I am thank you*  (this is a sample utterance for the WellIntent)  
Alexa says *That's great*  (you will add this into the Java Lambda function)  

### add the intents  

![Intent Schema](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/intentSchema.PNG)  

Replace the intents in this box with the ones below:

![Intents](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/intents.PNG)

(You can copy the text below and can edit if necessary to make it more readable:  
  {
  "intents": [    {      "intent": "AMAZON.CancelIntent"    },    {      "intent": "AMAZON.HelpIntent"    },    {      "intent": "AMAZON.StopIntent"    },    {      "intent": "AMAZON.RepeatIntent"    },    {      "intent": "WellIntent"    }  ]}  

The intents with the AMAZON prefix are always available for a skill and it is possible to write some code to deal with these but we won't do this here.  

### add the sample utterances

We will just have one of these for now.  When Alexa has said *...are you well?* she will be waiting for the WellIntent.  The sample utterances will tell Alexa what she is expecting you to say and she will react only if you say the sample utterance.  

The sample utterance for the WellIntent will be *Yes I am thank you*.  Add it into the Sample Utterances box as shown below:  

![Sample Utterances](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/SampleUtterances.PNG)

## Click the SAVE button to build the skill model.  

**You have now reached the end of what you can do until you have made the Lambda.**

Before you do this, find the resource ID for your skill.  It is at the top of the page and will look something like the one below.  You will need this later when you need to add it to your java code for the Lambda function.  Get familiar with it now.  

![Skill ID](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/SkillResourceID.PNG)