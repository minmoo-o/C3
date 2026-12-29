# Week 06: JavaScript for Web

## Week 06 Task

Typewriter Effect

Create a webpage where text appears as if being typed out. Think about different typing rhythms, patterns, or how multiple texts could be typed simultaneously.

Can you style and customise it or make it change over time? How can you aesthetically / conceptually link the contents of the text with the page design?
Optional prompts:

A poem that types itself line by line
Text that types at different speeds
Multiple sentences typing at once
Words appearing in reverse
Letters that pause for dramatic effect
A conversation between two typewriters
Technical hints:

Use split() to grab parts of your text
setInterval controls typing speed
Try different timings between characters
Store your full text in a variable, then reveal it gradually
querySelector to target where text appears
if you want to stop the setInterval function - example

## The Code (index.html)

For this week's task I included a typewriter effect to my website and background graphics using Ascii Art from https://emojicombos.com/stars-ascii-art. My aim in this task was to add personality to the website and to experiment with the relationship between technology and visuals to communicate my identity. The original website design was minimal in order to understand the columns and spacing, while I wanted to maintain certain minimalist features I wanted it to be more visually interesting.

### Typewriter Effect ###

https://www.w3schools.com/howto/howto_js_typewriter.asp

I originally just wrote the introductory paragraph into the HTML file

```
<p>
    A creative mind exploring the spaces
    between technology, art and spiritual
    human experience.
</p>
```

I then updated it to

```
<p id="typed-text"></p>
```
^ `id="typed-text"` means that it can be identified and typed out dynamically. If the paragraph is left empty the sentence can be typed through JavaScript instead of it appearing immediately 

```
const text = "A creative mind exploring the spaces between technology, art and spiritual human experience.";

const typedText = document.querySelector("#typed-text");

const letters = text.split("");

let index = 0;
```
^ The sentence is then stored by the text variable. `querySelector()` selects the paragraph with the ID `typed-text` which means that JavaScript can change the content ~ The `split("")` method separates the sentence into its characters including spaces. The index variable keeps track of which character needs to appear next

```
const typing = setInterval(function() {

    if (index < letters.length) {

        typedText.textContent += letters[index];

        index++;

    } else {

        clearInterval(typing);

    }

}, 60);
```
^ `setInterval()` runs a function at a time interval. In this code I set the interval to 60 milliseconds which means that every 60 milliseconds ~ `textContent += letters[index]` adds in the next character to the paragraph without removing the previous letters and then `index++` increases the index so that the next character can be typed afterwards

## The Code (style.css)

### Cursor ###

![alt text](Images/Image_01.jpeg)

I also decided to add a blinking cursor to make the typewriter effect feel more accurate to a digital interface 

```
#typed-text::after {
    content: "|";
    animation: blink 0.8s steps(1) infinite;
}

@keyframes blink {
    50% {
        opacity: 0;
    }
}
```
^ `::after` is a pseudo-element that inserts a vertical line after the typing is finished without needing to add another HTML element (https://www.w3schools.com/cssref/sel_after.php). The `keyframes` rule controls the blinking by making its opacity zero halfway through each frame

### Ascii Art ###

Light Mode             |  Dark Mode
:-------------------------:|:-------------------------:
![alt text](Images/image_02.jpeg)  | ![alt text](Images/image_03.jpeg)

Another thing that I added to the original website design was star graphics in order to make it more expressive and combining a celestial visual that represents the desired direction of my work ~ I used a star design from https://emojicombos.com/stars-ascii-art and used the text characters to recreate the artwork. It combined the visual design to the coding process and meant that I was able to further experiment with the typewriter task
![alt text](Images/Image_04.jpeg)

```
<div class="star-background" aria-hidden="true">
    <pre class="typed-star star-one"></pre>
    <pre class="typed-star star-two"></pre>
    <pre class="typed-star star-three"></pre>
    <pre class="typed-star star-four"></pre>
    <pre class="typed-star star-five"></pre>
    <pre class="typed-star star-six"></pre>
</div>
```
^ `<div>` contains the background stars. Then each `<pre>` element holds one version of the star design ~ it keeps the spaces and line breaks but means it can be moved around the screen 

```
const star = `
    [star artwork goes here]
`;
```
^ I stored the original star design inside a JavaScript template 

```
const stars = document.querySelectorAll(".typed-star");
```
^ This selects all six stars across the screen ~ I used `querySelector()` instead of `querySelector()` which selects one matching element

```
stars.forEach(function(typedStar, starNumber) {

    const starLetters = star.split("");

    let starIndex = 0;

    const speeds = [5, 12, 18, 8, 15, 10];

    const starTyping = setInterval(function() {

        if (starIndex < starLetters.length) {

            typedStar.textContent += starLetters[starIndex];

            starIndex++;

        } else {

            clearInterval(starTyping);

        }

    }, speeds[starNumber]);

});
```
^ forEach() applies the typewriter to effect each star because each star has its own index which will track its typing progress independantly ~ The speeds array gives each star a different typing speed which gives the website a more dynamic appearance and then finally the clearInterval() method stops each induvidual animation once it has finished typing 

```
.star-one {
    font-size: 13px;
    top: 2%;
    left: 3%;
    opacity: 0.3;
    transform: rotate(-8deg);
}

.star-two {
    font-size: 7px;
    top: 12%;
    right: 5%;
    opacity: 0.4;
    transform: rotate(12deg);
}

.star-three {
    font-size: 10px;
    top: 35%;
    left: 65%;
    opacity: 0.25;
    transform: rotate(8deg);
}
```
^ This section of code controls the position, rotation and size of the stars. `position:absolute` allows the background to cover the page without affecting the layout of the other elements

`width: 100%` and `height:100%` makes the background container match the dimensions of the body 
 
`pointer-events: none` this makes sure that the decorative stars don't interfere with the clicking navigation  

```
header,
.hero,
#about,
#work,
footer {
    position: relative;
    z-index: 1;
}
```
^ This ensures that the website content is above the background stars and are plainly decorative 