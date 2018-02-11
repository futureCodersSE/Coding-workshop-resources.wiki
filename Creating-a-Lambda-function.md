# Make a Lambda function in Java using Eclipse  

## First - get the AWS Toolkit plug-in so that you can work with AWS Lambda functions

Install the AWS Toolkit

In Eclipse go to the Help menu and select Install New Software
Help --> Install New Software:  
Fill in as shown  ![Installing toolkit](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/InstallAWSToolkit.PNG)

Click through the next couple of screens, accept the licence agreement and click Finish  

A new icon will be in the toolbar  ![AWS Icon](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/AWSIcon.PNG)

### **you are now set up to create a lambda function in Eclipse**  

To make it fairly simple to get started with this a project has been set up for you.  Download it and unzip it.  Save the *HelloThere* folder in your Documents folder.  

![HelloThere Project Template](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/HelloThere.zip) 

## Open the HelloThere project in Eclipse
In Eclipse, select *Open Projects from FileSystem*, click on Directory, browse to the HelloThere folder, select it and click on OK.  Then click on Finish.

In the Package Explorer pane (on the left) you should see the HelloThere folder.  Double click to open the folder, then open the src/main/java folder and then the com.amazonaws.lambda.demo package.  You will see a class already there - HelloSpeechletRequestStreamHandler.java.   This class deals with the interaction with the Alexa skill you have made in the Developer Console.   Double click to open it:

![Project in the Package Explorer](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/OpenProject.PNG)

### Add your Alexa skill ID  

The only thing you will need to do with this class is to add your Alexa Skill ID where indicated.  Copy it from your skill and paste it in.  Then Save.

## Edit the HelloSpeechlet class to make the HelloThere AlexaSkill

First, let's have a look at the code and try to make some sense of it:  
###1.  the import statements

These import objects from the Alexa speech libraries so that they can be used by the code in this class.  

###2. the class header

public class HelloSpeechlet implements Speechlet {  

This allows your class *HelloSpeechlet* to be able to do all the things that a Speechlet can already do and a few more things that you are going to add in the class.  This is useful as it means that some of the code you need is in the Speechlet and that keeps the HelloSpeechlet class clear of code and, therefore, easier to read.  

###3. @Override  

This means that the code in the method below the @Override line is redefining what a Speechlet does to customise it for your skill.  The *public void onSessionStarted(...* and the *public void onSessionEnded(...* methods will not do anything in this skill and so are both empty.  

###4.  onLaunch and onIntent
These methods are where the skill will happen and we will come back to these.  

###5.  // ALL CODE WRITTEN BELOW HERE DEALS WITH MAKING ALEXA SPEAK  

There are two methods **conversationMessage** and **finalMessage** below this line in the class.  

    // conversationMessage says a given message and waits for a response   
    private SpeechletResponse conversationMessage(String message) {  

and  
    // finalMessage says a given message and then the skill ends  
    private SpeechletResponse finalMessage(String message) {  

You will use these in response to *intents*

## Now let's code the skill logic.

