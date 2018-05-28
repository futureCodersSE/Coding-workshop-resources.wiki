# Make a Lambda function in Java using Eclipse  

## First - get the AWS Toolkit plug-in so that you can work with AWS Lambda functions

Install the AWS Toolkit

In Eclipse go to the Help menu and select Install New Software
Help --> Install New Software:  
Fill in as shown  ![Installing toolkit](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/InstallAWSToolkit.PNG)

Click through the next couple of screens, accept the licence agreement and click Finish  

A new icon will be in the toolbar  ![AWS Icon](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/AWSIcon.PNG)

### **You are now set up to create a lambda function in Eclipse**  

To make it fairly simple to get started with this a project has been set up for you.  Download it and unzip it.  Save the *DemoAlexaLambda* folder in your Documents folder.  

[DemoAlexaLambda template code](https://s3.eu-west-2.amazonaws.com/fc-workshop-resources/Alexa-Skills-Workshops/DemoAlexaLambda.zip) 

## Open the DemoAlexaLambda project in Eclipse

In Eclipse, select *Open Projects from FileSystem*, click on Directory, browse to the DemoAlexaLambda folder, select it and click on OK.  Then click on Finish.

In the Package Explorer pane (on the left) you should see the DemoAlexaLambda folder.  Double click to open the folder, then open the src/main/java folder and then the com.amazonaws.lambda.demo package.  You will see a class already there - DemoAlexaSpeechletRequestStreamHandler.java.   This class deals with the interaction with the Alexa skill you have made in the Developer Console.   Double click to open it:

![Project in the Package Explorer](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/OpenProject.PNG)

### Add your Alexa skill ID  

The only thing you will need to do with this class is to add your Alexa Skill ID where indicated.  Copy it from your skill and paste it in.  Then Save.

## Open and edit the DemoAlexaSpeechlet class to make the DemoAlexa AlexaSkill

First, let's have a look at the code and try to make some sense of it:  

###1.  the import statements

These import objects from the Alexa speech libraries so that they can be used by the code in this class.  

###2. the class header

public class DemoAlexaSpeechlet implements SpeechletV2 {  

This allows your class *DemoAlexaSpeechlet * to be able to do all the things that a SpeechletV2 can already do and a few more things that you are going to add in the class.  This is useful as it means that some of the code you need is in the SpeechletV2 and that keeps the DemoAlexaSpeechlet class clear of code and, therefore, easier to read.  

###3. @Override  

This means that the code in the method below the @Override line is redefining what a SpeechletV2 does to customise it for your skill.  The *public void onSessionStarted(...* and the *public void onSessionEnded(...* methods will not do anything in this skill and so are both empty.  

###4.  onLaunch and onIntent
onLaunch() runs when the skill is launched and will deliver the welcome response "Welcome to the demo Alexa skill by future coders".  

onIntent() will run when something is said that matches a sample utterance for an intent.  It will determine which intent this was and then run the code that you associate with this intent.  In general, it will also have a 'catch all' to deal with anything is doesn't recognise.  
<pre>
        if (intentName.equals("helloIntent")) {
            return helloResponse();
        } else {
            return unknownCommandResponse();
        }  
</pre>

###5.  *private SpeechletResponse speakMessage(String message, boolean finalMessage) {*  this is the code to get Alexa to speak a message.  It needs to know the message to speak and whether this is the final message of the skill or whether it will be followed by more conversation

###6.  // ALL CODE WRITTEN BELOW HERE DEALS WITH MAKING ALEXA SPEAK FOR YOUR PARTICULAR SKILL    

All methods below here deal with the delivery of a particular message, mostly in response to an intent:   
*welcomeResponse()*  
*unknownCommandResponse()*  
*helloResponse()*  
  

### You will need to upload the code to your AWS account (not the developer one).  

You will need to get access keys to your amazon account.

Login to the Amazon Console. https://aws.amazon.com/

Go to your Account settings and find your Security Credentials.  Create a new set of access keys, you will need the Access Key and the Secret Access Key.   

These keys are required for authentication and access permissions.  

The keys allow the function to be uploaded to the right account and to have permission to be uploaded.  

In Eclipse, open the drop down next to the ![AWS Icon](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/AWSIcon.PNG) and select Preferences (at the bottom).

![Entering access keys](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/accessKeys.PNG)  

Once you have applied this you can upload your function.  

### Uploading your function to AWS

Right click on the project name  ![Project in the Package Explorer](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/OpenProject.PNG)  then select Upload Function to AWS Lambda from the Amazon Web Services sub-menu.

![Upload Lambda Function](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/UploadLambda.PNG)  

Create a new function and call it DemoAlexa.  Click on Next.

On the next screen, enter a description of the function, select lambda-basic-execution as the IAM Role and create a new bucket.

![Upload lambda](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/UploadLambda2.PNG)  

[Now join it all together](join-your-alexa-skill-interface-with-your-lambda)  