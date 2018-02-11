# Making an Alexa skill

There are two parts to an Alexa skill:  
![Alexa skill components](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/AlexaSkill.PNG)

### Alexa skill
Amazon has a developer interface to be used to create the voice part.  This needs:  
* App Name
* Invocation Name (what you say to get it running)
* Intents (particular voice inputs and the possible things that could be said)
* Slots (specific data items that are needed to clarify what Alexa should do)
* Lambda function Amazon Resource Number (ARN)

### Lambda function
Eclipse has some plug-ins to allow you to develop and upload a Lambda function to your Amazon account.  This needs:  
* SpeechStreamRequestHandler (deals with the speech input and output)  
* Speechlet application (with the logic for the app)  
* Alexa skill Amazon Resource Number (ARN)  

### To develop the skill using Java as your programming language  
You will need:  
* An AWS account (this is different from an Amazon account used for purchasing items).  To create an account you should visit https://console.aws.amazon.com/console/home where you can create an account.  You can create an account on the Free Tier but you will need to enter credit card details.  
* An AWS developer account (this is another different account).  To create an account you should visit https://developer.amazon.com/, sign in and create a developer account.  This can be linked to the same email address as the AWS account.  
* Eclipse with the AWS plug in.  

 


