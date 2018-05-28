#  Final set up
Go back to your AWS account, where you got the access keys.

Go to the Lambda section, click on the menu icon on the left and then select Functions.  You should see your DemoAlexa function listed.

![Lambda functions](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/ConsoleLambda.PNG)  

Click on the function name (DemoAlexa).  We need to set the trigger for this function to Alexa Skills Kit so that it is Alexa that invokes the function.  

![Add trigger](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/AddTrigger.PNG)

### Configure the trigger  

Scroll down to the bottom of the page.  Paste the Alexa Skill ID into the box.  Then click Add then Save.  


![Add skill ID to trigger](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/AddSkillIDToTrigger.PNG)  

Finally  COPY THE LAMBDA ARN (in the top right of the page)  

![Lambda ARN](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/LambdaARN.PNG)  

## You have completed the lambda set up  

Now let's test the skill.  Go back to the developer console and open the DemoAlexa skill.  Open the Endpoints section, then paste the Lambda ARN into the Default region box.  Click on Save.  

![Link Lambda ARN](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/AlexaSkills/LInkLambdaARN.PNG)  

### Go to the Test section and test your skill.  
You can either type the words in or you can speak.

Type, or say, "future coders demo"  
When Alexa gives you the welcome message you can say "greet me" and you should get the message "replace with your own message". 

## CHALLENGE
TRY adding a second intent "GoodbyeIntent" which has sample utterances "say goodbye", "tell me goodbye" and "see you later".  Add these to the skill interface.  Then, add the new intent to the Java Lambda function. 
