# Creating HTML layout, styling with CSS

### Do this first
Look at the first ‘Try it yourself’ example on the page: https://www.w3schools.com/html/html_blocks.asp  

Make changes to get the following (_you will need to add an extra <div> and a <span>_):  

![Using div for layout](https://fc-workshop-resources.s3.eu-west-2.amazonaws.com/Principles+of+Coding/UsingDivForLayout.jpg)

### Separate CSS and HTML

Now separate your CSS and HTML code to make it neater and to make your CSS available for other pages.  

Create a new file in the editor and save it in the same folder as your index.html file.  Call it styles.css and make sure it is saved as a Cascading Style Sheet.  

Create two style classes: 
``` 
	.container{
		background-color:teal;
                color:black;
                padding:24px;
	}

	.emphasis{
		font-weight:bold;
		color:teal;
	}
```
***
Now you can change the HTML style attributes to CSS classes  
	(e.g. ```<div class="container"> and <p class="emphasis">```)  

Your HTML page needs to be able to find the file with the CSS classes in.   
Visit the tutorial HTML Head to learn what can be controlled in the <head> part of a web page.  Add <head></head> section to your index.html web page with a link to your styles.css stylesheet.  

### Try this:

Create a new folder called Itinerary.  
Using your text editor create two new files called:  
* index.html
* styles.css

Add a ```<head></head>``` section to the index.html file with:
```
<title>
<meta charset
<meta viewport
<link rel="stylesheet"  href="styles.css" />
```
***
### Create this:

Picture files can be downloaded from here:
001-home.png
005-music.png
009-nature.png

Each picture is a link which goes to the corresponding page (home.html, music.html, nature.html).  Create these files in the same folder as your index.html file.  Store the images in the same folder as well OR create an images folder in the folder that already contains your html files.  The link to an image will be, for example, "images/001-home.png"


When the links are clicked on each will bring up the corresponding page.  Each has a link to Go Back to the index.html page.:



Hint:
To make the background div the same height as the browser window add the following to the CSS style:

	position:fixed !important;
	position:absolute;
	top:0;
	right:0;
	bottom:0;
	left:0;

To put the images in the center of the boxes vertically you can set the top and bottom margins to 1.2em (ie 20% more than default)  

## Takeaways:
* Be able to create a layout for a page using the DIV tag
* Be able to use w3schools tutorials to experiment with layouts and styles
* Be able to create a set of styled web pages using a text editor and browser






