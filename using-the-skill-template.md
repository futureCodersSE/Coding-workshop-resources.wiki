# Using the Skill Template

### 1. Download the template [SkillTemplate.zip](https://s3.eu-west-2.amazonaws.com/fc-workshop-resources/Alexa-Skills-Workshops/SkillTemplate.zip)  

### 2. Unzip the SkillTemplate folder and move it to your Eclipse workspaces folder.  

### 3. Open Eclipse    
If your Eclipse environment is set up correctly, the SkillTemplate project should be in the list.  If not, choose Open Projects from File System, find the SkillsTemplate folder, select it and click on Open.  

### 4. Open the _src/main/java_ folder and then open the package _com.amazonaws.lambda.demo_

### 5. Open the file SkillSpeechletRequestStreamHandler.java and add the id for your skill in between the speech marks on the following line:
<pre>
      String appId = "";
</pre>
(If you don’t have the ID yet, leave it for now but you must remember to come back and fill it in later).  
  
That’s it.  You are now ready to program your skill.  All programming goes in the Responder.java file which defines the Responder class.  If you made the Heads or Tails game following the [Trinket tutorial](https://github.com/futureCodersSE/Coding-workshop-resources/wiki/trinket-java-responder) then you can just copy the code directly across from the Responder.java code in Trinket to replace the code in the Responder.java file in your Eclipse project.  IMPORTANT Make sure you leave the package reference (the very first line at the top of the file - probably _package com.amazonaws.lambda.demo;_) but you can replace the rest of the file with your Trinket code.  

### 6. There are three sections to fill in:
* getWelcomeMessage() - add the first thing that Alexa will say when the skill is invoked.  
* getIntentMessage(String intentName) - intentName will have been filled in.  You should add the code here to deal with each intentName that might be received (you will have created these in your skill).  
* getResponseStatus(String intentName) - intentName will have been filled in.  You should add code here to set status for final if the intentName is one that will be the final action of your skill.  

### 7. Make sure that there are no errors in your code  
 (no red boxes with crosses in), then upload to your AWS Lambda account (right-click on the package com.amazonaws.lambda.demo, then select Amazon Web Services and then Upload function to AWS Lambda.  
