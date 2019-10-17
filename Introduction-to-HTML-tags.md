This is a good introductory tutorial covering some well-used HTML tags (paragraphs, headings, tables, text formatting, lists, hyperlinks, colours, styles, iframes and fonts.

## Do this first

[HTML Tutorial for Beginners](https://websitesetup.org/html-tutorial-beginners/)

### When you have completed it, have a go at making a STATIC website:
A static website is one that has navigation but doesn’t deal with any sort of data and the content is always the same.   A static website can be written in HTML and CSS only.

### Exercise 1

Here is the HTML code for a very basic web page:
```
<!DOCTYPE html>
<html>
	<head>
		<title>My first web page</title>             
	</head>

	<body>
		Hello there!
	</body>
</html>
```

This is almost the most basic HTML file that you will see.  It has a <head> section where information about the page is described (ie its title, any links to stylesheets, keywords, device information, etc).

The first line says that this page is written in HTML5.  
The <html> tags enclose all the HTML code for the page
The <head> tags enclose the "meta" data about the page
The <title> tags enclose the page title that will display in the browser tab for this page
The <body> tags enclose the actual stuff that will appear on the page

Try it out.  Copy the code above into a text editor (e.g. Visual Studio Code).

Save the file and call it _"index.html"_

_index.html_ is generally the name for the landing page (home page) for any website and is loaded automatically by the browser when it reaches the site's domain.  Find the file in the file explorer or finder.  Open it with a couple of different browsers.  It should look similar in each browser.

### Exercise 2

Make a second page called withList.html.   

Copy the code from index.html and remove the line that says “Hello there”.  

In the body, firstly, add a header  
```
		<h1>Here is a list</h1>
```

Try it out - The text is a heading (style h1)  

### Exercise 3

Now add a list:  
```
<ul>
   <li>List item 1 (maybe a shopping site, may have a picture)</li>
   <li>List item 2 (maybe a shopping site, may have a picture)</li>
   <li>List item 3 (maybe a shopping site, may have a picture)</li>
   <li>List item 4 (maybe a shopping site, may have a picture)</li>
   <li>List item 5 (maybe a shopping site, may have a picture)</li>
   <li>List item 6 (maybe a shopping site, may have a picture)</li>
   <li>List item 7 (maybe a shopping site, may have a picture)</li>
</ul>
```
Try it out - you have added a list of items.

**CHALLENGE - test your general IT skills and edit an existing page**
Download the folder template.zip from https://s3.eu-west-2.amazonaws.com/principles-of-coding/template.zip

Unzip it and rename the html file to index.html.  Then run it.
Edit this page so that you replace the picture with one of your own, write your own text and change the logo in the header (search on the internet for a suitable image and logo, download to the folder that contains your web page.  You might need to edit the size of the image)


