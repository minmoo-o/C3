# Week 01: The Anatomy of a Web Page Part 01

## Week 01 Task

Make sure you've finished the task from Hr 2, as you'll need it to complete this task. Finish it BEFORE looking at the accessibility resources & style it however your like.

Make a copy of the task from Hr 2. Make at least 1 new version of it and make the text easy to read according to the guidelines from resources below. Think about:
font size,
colours and contrast
line length
line spacing
semantic structure: include at least section, 2 header levels, paragraph tags.

Add an image to the page and ensure to add alt text.

In the documentation, include ~200 words on: 
screenshots of the different page versions
a description of what you did
a reflection on how the accessibility & readability of your page changed.
Task 2 (optional):

Work out how to download a local version of a webpage such as bbc.co.uk or other complex site.
Repurpose or restructure elements of that site so it looks or functions differently.

# Week 01: Hour 02 Task

![alt text](Images/image_01.jpeg)

For my first website design I opted for a simple centered layout with basic text and a monotone colour pallete.

## The Code ##

``` HTML
<!DOCTYPE html>
<html>
<head>
    <title>About Me</title>
    <link rel="stylesheet" href="style.css">
</head>
```

` !DOCTYPE html> ` Declares that the document uses HTML The ` <html> ` tag opens the HTML document, while ` <head> ` contains information about the webpage that is not directly displayed. The ` <title> ` element sets the name shown in the browser tab. The ` <link> ` element connects the external CSS file, style.css, to the HTML document so that the browser can apply the file.

``` HTML
<body>
    <h1>Min's Minutes</h1>
```
The ` <body> ` element contains all the content displayed on the page. The ` <h1> ` element creates the main heading.

```HTML
<h2>About me</h2>

<p>
    My name is Jasmine Franklin, I am a UAL BSc Creative Computing student who enjoys combining the arts and technology to express knotty ideas.
</p>
```
The ` <h2> ` element creates a smaller heading underneath the main title. The ` <p> `element creates a paragraph containing the introduction. The closing ` </p> ` tag shows where the paragraph ends.

```HTML
<h2>My Interests</h2>

<p>
    I enjoy music, art and design. I like being creative and finding inspiration in the natural world around me and incorporating it into my work.
</p>
```
The second ` <h2> ` is the interests section. The paragraph contains information about my interests and sources of inspiration. Using separate heading and paragraph elements keeps the content easy to navigate.

```HTML
<h2>My Personality</h2>

<p>
    I would describe myself as imaginative and independent. I enjoy learning new skills and expressing my personality through creativity in computing.
</p>
```
The final ` <h2> ` element introduces the personality section. The ` <p> ` element contains a description of my personality and how I express myself through computing. This follows the same structure as the previous sections.

```HTML
</body>
</html>
```
The ` </body> ` tag closes the visible content section so that there is no more webpage content to display. The ` </html> ` tag closes the HTML document.

## Week 01 Task

![alt text](Images/image_02.jpeg)

In the second version, I changed the background colour to light blue and the text to darker shades to improve colour contrast and readability. I changed the font from Times to Arial which is a clear sans-serif typeface, and set the paragraph font size to 20px. I added line-height: 1.5 to increase the spacing between lines, making paragraphs easier to read. I used max-width to limit the content width and prevent long lines of text. I also added padding and margins to create more space between elements and improve the page layout.

In the HTML, I introduced a ` <section> ` element to group the content and used ` <h1>, <h2> and <p> ` tags to create a clear structure. I added an image using the ` <img> ` element and included an alt attribute so screen readers can describe it to users who may be visually impaired.

Original Design             |  Improved Design
:-------------------------:|:-------------------------:
![alt text](Images/image_03.jpeg)  |  ![alt text](Images/image_04.jpeg)

Once I had changed the original design to be more accessible to a wider audience I wanted to try and add more aesthetic changes to improve the appearance, I decided that adding a boarder wouldn't decrease the readability but the colour could be distracting so lightened it closer the background colour. 