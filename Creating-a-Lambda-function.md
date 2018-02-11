# Make a Lambda function in Java using Eclipse  

## First - get the AWS Toolkit plug-in so that you can work with AWS Lambda functions

Install the AWS Toolkit

In Eclipse go to the Help menu and select Install New Software
Help --> Install New Software:  
Fill in as shown  ![Installing toolkit](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/InstallAWSToolkit.PNG)

Click through the next couple of screens, accept the licence agreement and click Finish  

A new icon will be in the toolbar  ![AWS Icon](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/AWSIcon.PNG)

### **You are now set up to create a lambda function in Eclipse**  

To make it fairly simple to get started with this a project has been set up for you.  Download it and unzip it.  Save the *HelloThere* folder in your Documents folder.  

[HelloThere Project Template](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/HelloThere.zip) 

## Open the HelloThere project in Eclipse

In Eclipse, select *Open Projects from FileSystem*, click on Directory, browse to the HelloThere folder, select it and click on OK.  Then click on Finish.

In the Package Explorer pane (on the left) you should see the HelloThere folder.  Double click to open the folder, then open the src/main/java folder and then the com.amazonaws.lambda.demo package.  You will see a class already there - HelloSpeechletRequestStreamHandler.java.   This class deals with the interaction with the Alexa skill you have made in the Developer Console.   Double click to open it:

![Project in the Package Explorer](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/OpenProject.PNG)

### Add your Alexa skill ID  

The only thing you will need to do with this class is to add your Alexa Skill ID where indicated.  Copy it from your skill and paste it in.  Then Save.

## Open and edit the HelloSpeechlet class to make the HelloThere AlexaSkill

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

    // finalMessage says a given message and ends the session   
    private SpeechletResponse finalMessage(String message) {   

You will use these in response to *intents*

## Now let's code the skill logic.

First - let's deal with the message when the skill starts up.  

We want it to say "Hello there, are you well?" when we invoke the skill.  To test that this will work we can use conversationMessage("Hello there, are you well?");  This will say the message and then wait for an answer from you.  We need to return this conversationMessage to the Alexa stream handler in order to get Alexa to speak.  

add the line: return conversationMessage("Hello there, are you well?);  

to the onLaunch(... method.  It will look similar to the code below:  

    @Override  
    public SpeechletResponse onLaunch(final LaunchRequest request, final Session session) throws SpeechletException {  
    	return finalMessage("Hello there, are you well?");  
    }  

Second - let's add a response to the WellIntent (ie you said  *Yes I am thank you*)  

The code needs to wait for the WellIntent to be activated (ie it waits for you to say *Yes I am thank you* and this triggers the intent.

We need to add code to the onIntent(... method to tell it what to do if the WellIntent has been received:  
First we need to get the current 'intent'.  The code to do this is:  

        //get the current intent  
    	Intent intent = request.getIntent();  
        String intentName = (intent != null) ? intent.getName() : null;  

Next we need to find out if the intent was the WellIntent (ie you said *Yes I am thank you*)  
So if you said *Yes I am thank you*, which is the sample utterance for the WellIntent, then an intent request with the name WellIntent will have been triggered and you can return the *That's great* message to Alexa and then stop the skill.  If it wasn't WellIntent then something was said that Alexa didn't understand and she will be told that the intent was invalid.  

        if(intentName.equals("WellIntent")) {  
        	return finalMessage("That's great");  
        }  
        else {  
        	throw new SpeechletException("Invalid Intent");  
        }  

### Now you are ready to give it a try.  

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

Create a new function and call it HelloThere.  Click on Next.

On the next screen, enter a description of the function, select lambda-basic-execution as the IAM Role and create a new bucket.

![Upload lambda](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/UploadLambda2.PNG)  

#  Final set up
Go back to your AWS account, where you got the access keys.

Go to the Lambda section, click on the menu icon on the left and then select Functions.  You should see your HelloThere function listed.

![Lambda functions](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/ConsoleLambda.PNG)  

Click on the function name (HelloThere).  We need to set the trigger for this function to Alexa Skills Kit so that it is Alexa that invokes the function.  

![Add trigger](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/AddTrigger.PNG)

### Configure the trigger  

Scroll down to the bottom of the page.  Copy the Alexa Skill ID into the red box.  Then click Add then Save.  


![Add skill ID to trigger](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/AddSkillIDToTrigger.PNG)  

Finally  COPY THE LAMBDA ARN (in the top right of the page)  

![Lambda ARN](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/LambdaARN.PNG)  

## You have completed the lambda set up  

Now let's test the skill.  Go back to the developer console and open the HelloThere skill.  Navigate to the Configuration page and select Lambda as the Service Endpoint, then paste the Lambda ARN into the Default box.  Click on Save, then on Next.  

![Link Lambda ARN](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/LInkLambdaARN.PNG)  

### Go to the Test Simulator and test your skill.  
You can either type the words in or you can speak.

Type, or say, "greet me with hello"  
When Alexa asks if you are well say "Yes I am thank you". 

## Have a go at adding another intent called *NotWellIntent* with a sample utterance of *No I am not so good*.  Alexa should respond with *I am sorry to hear that*.

## Now try to get the first part of the LookAfterMe skill working (just edit this program).
