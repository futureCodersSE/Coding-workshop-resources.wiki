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
