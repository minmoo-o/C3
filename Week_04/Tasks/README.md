# Week 04: CSS Layouts and Responsive Design

## Week 04 Task
Task:

Intro video:
Watch and follow at least one of these tutorials on Grid systems in Figma.
Design-focused
https://www.youtube.com/watch?v=HcQ6Hd7y-ew

Practical, extended playlist with design inspirations
I recommend this YouTube account for general Web Design tips
https://www.youtube.com/watch?v=nZ2BJt9PgKE&list=PLq7GcFt99FA6AA4QZfieEA5H7uzRNhbX4

Quick, mobile-focused
https://www.youtube.com/watch?v=FhGdLUW_8S0

Slow-paced interface walk-through
https://www.youtube.com/watch?v=hYu69kgxmLg

2. Optionally:
3-hr Figma crash course which I found helpful (please note following it with pauses will take longer):
https://www.youtube.com/watch?v=QJBP2uy8LcU

3. Main part:
Start designing the main page of your portfolio website using Figma. For this task, use a column system. The final version of your website does not need to be based on columns if you don't want it to be. The homework submission for this week needs to be based on columns.

For the final assessment, please include a public link to the Figma board.
Optional video on design tips

4. Optional / extended task:
Can you design the layout, or at least wireframes, for the 5 (or at least 3) different typical screen sizes from the lecture? Reference code for media selectors

Please note your final website needs to be responsive.

## Week 04 Task

# Website Development – Technical Progress

![alt text](../Images/Image_01.jpeg)
^ This image shows my Figma Prototype layout for my website, I had difficulty changing the image in the HTML version of 

So far, I have developed the main structure of my personal portfolio website using HTML and CSS in Visual Studio Code. I started by separating the code into two files, `index.html` and `style.css`, which allowed me to manage the webpage content and visual styling independently.

In my HTML, I used elements such as `<header>`, `<nav>`, `<section>` and `<footer>` to organise the different areas of the website. I created a navigation bar with anchor links to the About, My Work and Contact sections. I also added a section containing my personal introduction and portrait image, followed by an About Me section and a Selected Work section displaying three creative projects.

![alt text](../Images/Image_02.jpeg)
^ This screenshot was before I had added the photograph of myself and more text

For the CSS file, I established a consistent visual identity using a neutral background, muted colours and serif typography to make it easy to read and therefore more accessible. I used properties such as `font-size`, `line-height`, `margin`, `padding` and `text-align` to control typography, spacing and alignment.

I introduced CSS Grid using `display: grid` and `grid-template-columns` to organise the introduction and portrait into two columns, and the project cards into three columns. I also used CSS Flexbox for the navigation layout and to arrange the columns.

To make the website responsive, I added media queries at 900px and 600px. These adjust the layout for tablet and mobile screens by changing the number of columns, reducing font sizes and stacking content vertically. I included the viewport meta tag so the webpage scales correctly on mobile devices.

![alt text](../Images/Image_03.jpeg)

I have also been working on linking my portrait image through the HTML `img` element and its `src` and `alt` attributes. I am continuing to check the image file path and test the layout across different screen sizes.

## The Code (index.html)
```
<!DOCTYPE html>
<html>

<head>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <title>Jasmine Franklin Portfolio</title>

    <link rel="stylesheet" href="style.css">
</head>
```
^ This section sets up the HTML document. `<!DOCTYPE html> ` tells the browser that the page uses HTML and the viewport metatag helps the website display correctly on different devices such as mobile phones, tablets and on a computer which is what the task required.

```
<section class="hero">

    <div class="intro">

        <h1>Jasmine Franklin</h1>

        <h2>Creative Computing · London</h2>

        <p>
            A creative mind exploring the spaces
            between technology, art and spiritual
            human experience.
        </p>

    </div>

    <img src="Images/image_01.jpeg"
         alt="Portrait of Jasmine Franklin">

</section>
```
^ In this section the hero is the main header and indroductionary area of my website. I used a `<div>` with the class `intro` to group the heading, subtitle and introduction paragraph together.

The `<h1>` in this instance includes my name and the `<h2>` gives information about my studies and location which would make networking via my website easier. After this, I used the `<img>` element in order to display my photograph. The `src` attribute shows where the image is stored and the `alt` attribute is the text description for accessibility purposes if the user is using a screen reader as well as in the case that the image cannot be displayed. 

```
<section id="about">

    <h2>About Me</h2>

    <p>
        I am a Creative Computing BSc student at
        the University of the Arts London. I am
        interested in how code, digital media and
        creative thinking can come together to
        tell stories and express complex ideas.
    </p>

</section>
```
^ This part of the code is dedicated to my studies and creative interests, I would like to develop this more but currently it utilises `id = "about"` to link it to the navigation bar in the top right of the screen

```
<section id="work">

    <h2>Selected Work</h2>

    <div class="projects">

        <div class="project">
            <h3>Visual Poetry</h3>
            <p>Exploring hyperlinks as an artistic tool.</p>
        </div>

        <div class="project">
            <h3>Web Development</h3>
            <p>Experimenting with HTML and CSS.</p>
        </div>

        <div class="project">
            <h3>Creative Computing</h3>
            <p>Combining art and technology.</p>
        </div>

    </div>

</section>
```
The Selected Work section displays three examples of creative areas I am interested in. The outer `<div class="projects">` groups the projects together, while each `<div class="project">` contains an individual project title and description.

The different class names allow CSS to style the overall project layout and each card separately. The id="work" also connects this section to the My Work navigation link.

```
<footer id="contact">
    Jasmine Franklin · UAL · London
    <p>Always becoming.</p>
</footer>
```
^ The `<footer>` creates the bottom section of the website. It displays my name, university and location and is then followed by a short personal tagline.

The `id="contact"` then connects the footer to the Contact navigation link, allowing users to jump directly to the bottom of the page, this makes the user expereince easier and more enjoyable.

## Code (style.css)
```
body {
    background-color: #f2eee5;
    color: #383b2e;
    font-family: Georgia, serif;
    margin: 0;
    padding: 30px;
}
```
^ This section of my code controls the overall appearance of the website. The background-color used a whiteSmoke background, while colour sets the main text colour to a dark earthy green.

![alt text](../Images/Image_04.jpeg)
^ The font-family uses Georgia as the main typeface. margin: 0 removes the browser's default outer spacing, and padding: 30px adds space between the content and the edges of the page.

```
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px;
}

nav a {
    color: #383b2e;
    text-decoration: none;
    margin: 10px;
}
```
^ The header uses `display: flex` to position the name and navigation links next to each other. `justify-content: space-between` pushes them to opposite sides of the header, while `align-items: center` aligns them vertically.

The navigation links use the same dark text colour as the rest of the website. `text-decoration: none` removes the default underline, and `margin: 10px` creates spacing between the links.

```
h1 {
    font-size: 45px;
    font-weight: normal;
}

h2 {
    font-weight: normal;
}

p {
    font-family: Arial, sans-serif;
    font-size: 16px;
    line-height: 1.8;
}
```
^ This section controls the appearance of headings and paragraphs. The main heading is set to 45 pixels this makes my name stand out as the largest text on the page which helps with navigation of the main webpage.

The `font-weight: normal` property removes the default bold styling from the headings. Paragraphs use Arial instead of Georgia, creating a contrast between the headings and body text. The `line-height: 1.8` increases the space between lines, making paragraphs easier to read and more accessible for the user.

```
.hero {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 40px;
    align-items: center;
    padding: 50px;
}

.intro {
    max-width: 450px;
}

.hero img {
    width: 100%;
    max-width: 350px;
    height: auto;
    border-radius: 10px;
}
```
^ The hero section uses CSS Grid to create a two-column layout. grid-template-columns: `1fr 1fr` divides the space into two equal columns, placing the introduction text and portrait next to one another.

The `gap: 40px` creates space between the columns, and `align-items: center` vertically aligns their contents. The padding adds space around the section.

The `.intro` class limits the width of the text to 450 pixels. The image uses width: 100% so it can fit within its column, while max-width: 350px prevents it from becoming too large. height: auto keeps its proportions, and `border-radius: 20px` gives it slightly rounded corners.

```
#about {
    padding: 40px;
    max-width: 700px;
}
```
^ This styling targets the About section using its ID. The padding creates space around the text, while max-width: 700px limits the width of the section so the paragraph does not stretch too far across the screen.

```
.projects {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.project {
    background-color: white;
    padding: 25px;
}
```
^ The projects section uses CSS Grid to arrange the three project cards in equal columns. `repeat(3, 1fr)` creates three columns of equal width, and `gap: 20px` adds spacing between them.

Each `.project` card has a white background and 25 pixels of internal padding. This separates the project descriptions from the whiteSmoke background and makes each project easier to distinguish. 

```
footer {
    text-align: center;
    padding: 40px;
}
```
^ The footer text is centred using `text-align: center`. The padding adds space around the content which separates the footer from the projects section above it.

```
@media screen and (max-width: 900px) {
```
^ This section of code applies the styles inside it when the screen width is 900 pixels or less.
- The body padding reduces to 20 pixels to create more usable space
- The header padding reduces to 10 pixels
- The main heading becomes smaller it changes it from 45 to 35 pixels
- The hero section keeps its two-column layout but reduces the gap and padding
- The projects grid changes from three columns to two columns
- The About section padding reduces to 25 pixels

This makes the website more compact on tablet-sized screens while keeping the main layout intact

**Mobile Design**
```
@media screen and (max-width: 600px) {
```
^ This applies when the screen width is 600 pixels or less. It changes the layout to suit smaller mobile screens
- The body padding reduces to 15 pixels
- The header changes to a vertical layout using `flex-direction: column`
- The navigation moves below the name with additional top margin
- The hero section changes from two columns to one using `grid-template-columns: 1fr`
- The introduction text becomes centred
- The image is centred using `margin: auto`
- The main heading reduces to 30 pixels
- The projects grid changes to one column, stacking the cards vertically
- The About section padding reduces to 15 pixels
These changes make the content easier to read and navigate on a phone, preventing the two-column desktop layout from becoming too narrow
