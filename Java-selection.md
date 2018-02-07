# Writing a Java class that uses variables and selection

To complete this project you will need to know:  
* How to create a java project containing one class with a main(String[] args) method which can read and write in the console
* How to use variables to store data that the class needs to do its processing
* How to create a method within a java class that can carry out one particular function

## Recap
![Create a java project](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/Java/JavaProject.jpg)

![](https://s3.eu-west-2.amazonaws.com/aws-futurecoders-files/PictureFiles+for+GitHub+Pages/Java/JavaProject2.jpg)

## Quick practice
### Project and class - read and write using a variable
Write a class that has a Scanner variable for input and a String variable to store text that has been typed in.  
Prompt the user to answer a question - "How are you feeling today?"  
Read the answer to the question.  
Print the message "You said you are feeling" + *<<user's response>>* + "today".  

**Test:**  
How are you feeling today?   
*Great*  
You said you are feeling Great today*   

### Using a method to deal with the output
Edit the first project to add a new method called private void dealWithAnswer(){}  
Replace the Print the message line (above) with a call to the new method (dealWithAnswer())  
Add code to the dealWithAnswer() to print the message "You said you are feeling" + *<<user's response>>* + "today".  

**Test:**  
How are you feeling today?   
*Great*  
You said you are feeling Great today  

## Selecting code (if else statement)

When you want the sequence of events to be dependent on a user's input, you can use an "if" statement.  You can add an "else" to this for an alternative next step and, to make it more flexible, you can use a sequence of "else if"s.  

### Using if  

Try this:  
edit your code to replace the call to dealWithAnswer() with a call to a new method dealWithGreat() only if the answer was *Great*.  dealWithGreat() will print the message "Are you going out or staying in?".  Otherwise, it will do nothing.  

if(response.equals("Great")){  
dealWithGreat();  
}    

**Test 1:**  
How are you feeling today?  
*Great*  
Are you going out or staying in?  

**Test 2:**   
How are you feeling today?  
*OK*  

### Using if and else if  
Now add alternative route for if the user says "OK".  You will add another new method called dealWithOK().  

if(response.equals("Great")){  
dealWithGreat();  
}   
else if(response.equals("OK")){  
dealWithOK();  
}  

**Test 1:**   
How are you feeling today?    
*Great*   
Are you going out or staying in?   

**Test 2:**    
How are you feeling today?   
*OK*   
Here is a multiplication question to really wake you up.  What is 3 times 4 times 5?    

**Test 3:**    
How are you feeling today?    
*Not so good*   

**Now your turn**  
Add another else if to deal with if the answer is "Not so good".  Here are the tests:  

**Test 1:**    
How are you feeling today?  
*Great*  
Are you going out or staying in?  

**Test 2:**  
How are you feeling today?  
*OK* 
Here is a multiplication question to really wake you up.  What is 3 times 4 times 5?  

**Test 3:**  
How are you feeling today?  
*Not so good*  
I’m sorry to hear that.  Do you want to hear a joke?  

**Test 4:**  
How are you feeling today?  
*I'm not going to answer that*   

### Using if, else if and else  
 
You should always have a *catch all* option so that the program knows what to do if none of the conditions have been met.  

**Test 4:**  
How are you feeling today?  
*I'm not going to answer that*   
Sorry I didn't get that.  

## Mini project
Now add some code after each of the calls to the methods (dealWithGreat(), dealWithOK(), dealWithNotSoGood() to read the response to the question asked.  You should aim to write some more methods (dealWithIn(), dealWithOut(), dealWithMultiplicationAnswer(), etc).  

Are you going out or staying in (responses would be *out* or *in*) if *out* print "OK have a great day.  Make sure you remember to take:  ", if *in* print "“A day in, how exciting, you could: “ then will select a random suggestion from the list below"  (you will add the random ends to these later).   
  
multiplication question (response would be a number, if it is 60 then print "Fantastic, have a great day", otherwise print "Not right this time.  Have a great day anyway.  Oh, and the answer was sixty").    

Do you want to hear a joke? (response would be *Yes* or *No*), if *Yes* print a "Joke will be told" messsage, if *No* print “Maybe not a good time for a joke.  I really hope your day brightens up", if anything else print "Let’s leave it for now.  Hope the day gets better".  

**Test 1:**  
How are you feeling today?  
*Great*  
Are you going out or staying in?  

**Test 1a:**  
How are you feeling today?  
*Great*  
Are you going out or staying in?  
*Out*  
OK have a great day.  Make sure you remember to take:  

**Test 1b:**  
How are you feeling today?  
*Great*  
Are you going out or staying in?  
*In*  
A day in, how exciting, you could: “ then will select a random suggestion from the list below  

**Test 1c:**  
How are you feeling today?  
*Great*  
Are you going out or staying in?  
*Not sure*  
Sorry I didn't get that.  

**Test 2:**  
How are you feeling today?  
*OK* 
Here is a multiplication question to really wake you up.  What is 3 times 4 times 5?   
*60*  
Fantastic, have a great day  

**Test 2a:**  
How are you feeling today?  
*OK*  
Here is a multiplication question to really wake you up.  What is 3 times 4 times 5?   
*50*  
Not right this time.  Have a great day anyway.  Oh, and the answer was sixty  

**Test 3:**  
How are you feeling today?  
*Not so good*  
I’m sorry to hear that.  Do you want to hear a joke?  
*Yes*  
Joke will be told  

**Test 3a:**  
How are you feeling today?  
*Not so good*  
I’m sorry to hear that.  Do you want to hear a joke?  
*No*  
Maybe not a good time for a joke.  I really hope your day brightens up  

**Test 3b:**  
How are you feeling today?  
*Not so good*   
I’m sorry to hear that.  Do you want to hear a joke?   
*Go away*  
Let’s leave it for now.  Hope the day gets better    

**Test 4:**  
How are you feeling today?    
*I'm not going to answer that*   
Sorry I didn't get that  

### Now learn how to get a random item from a list before you start the next challenge.

[Getting a random item from a list](writing-a-java-method-that-returns-a-random-item-from-a-list)
