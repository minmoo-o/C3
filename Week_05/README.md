# Week 05: CSS Positions and Transformations

## Week 05 Task

- Make sure you're up-to-date with Week 4 homework. If not, start there as you'll need it.
If you're happy with the column layout, make a copy. If you don't want to work with a column layout, you can make a new file and start from scratch. Continue working on your website. Before next week, make sure you:
- have a basic design for your main page.
- know if the rest of the information will be separate pages or sections, and have these planned.
- have picked fonts, text sizes, and a main colour palette.
- You have at least 2 colour modes (light / dark). Optionally, there could be more, for example high-contrast.
- Your have designed the layout for at least 3 different screen widths, and ideally 5-6 (refer to last weeks' resources).
- You have integrated up-to-date homeworks in the website prototype.
Tip for today: start with several quick mockups/early ideas before getting into more details at home.

## The Code (index.html)

In the previous rough website design I only included one colour palette which included a whitesmoke background and navy text. To improve the accessibility for potential users I added a button to the header which would allow them to switch between light and dark mode ~ this makes the design more flexible.

Light Mode             |  Dark Mode
:-------------------------:|:-------------------------:
![alt text](Images/image_01.jpeg)  | ![alt text](Images/image_02.jpeg)

```
<button id="theme-toggle" type="button">
    Switch to dark mode
</button>
```
^ In this line of code the `id="theme-toggle" type="` identifies the id so that JavaScript can find it.

```
const themeButton = document.getElementById("theme-toggle");

themeButton.addEventListener("click", function() {
    document.body.classList.toggle("dark-mode");
});
```
^ I then added this so that it could detect when the button has been clicked. `getElementById()` finds the button and `addEventListener("click")` waits for the user to click it. After this the 'classList.toggle()'adds the dark-mode class to the body when it is not already there, or removes it when it is. 


## Code (style.css)

In the orignal website I used a light background and navy text. In dark mode, the background changes to a dark blue-gray and the main text becomes cream ~ this makes it more readable while creating a darker appearance 

I added this new CSS class for the dark theme 
```
body.darkmode {
    background-color: #2021b;
    color: #f2eee5;
}
```
^ This changes the background and text colours whenever the dark-mode class is in use ~ I also added seperate rules for the navigation links and projects
```
body.dark-mode nav a {
    color: #f2eee5;
}

body.dark-mode .project {
    background-color: #38394a;
    color: #f2eee5;
}
```
^ This makes sure that the navigation and projects also change colour instead of keeping the original light-mode styling 

### Theme Button Appearance ###

When the device is in light mode the button has a navy background and white text ~ In dark mode the button changes to a cream background with dark text 

Light Mode             |  Dark Mode
:-------------------------:|:-------------------------:
![alt text](Images/image_03.jpeg)  | ![alt text](Images/image_04.jpeg)

```
button {
    background-color: navy;
    color: white;
    border: none;
    padding: 10px 15px;
    cursor: pointer;
}
```
^ I used this to add the button for the Dark/Light Mode

```
body.dark-mode button {
    background-color: #f2eee5;
    color: #20212b;
}
```
^ Then I added a seperate appearance for the button when the device is in dark-mode

```
if (document.body.classList.contains("dark-mode")) {
    themeButton.textContent = "Switch to light mode";
} else {
    themeButton.textContent = "Switch to dark mode";
}
```
^ The `cursor: pointor` changes the mouse cursor when hovering over the button which shows the user that it is interactive 

I also added JavaScript to change the button text depending on the theme

```
if (document.body.classList.contains("dark-mode")) {
    themeButton.textContent = "Switch to light mode";
} else {
    themeButton.textContent = "Switch to dark mode";
}
```
^ The `classList.contains()`checks whether dark mode is being used. The button text would then change so that the user knows which mode they can switch to

Before adding this line of code there was no transition between changing the appearance of the website. I added a short transition so the background and tex colours change more smoothly

```
body {
    transition: background-color 0.3s, color 0.3s;
}
```
^ `transition` controls how quickly the colours change. and the value means thatit will currently take 0.3 seconds, this makes the visuals more subtle and aesthetically pleasing to the user

### Header Spacing ###

![alt text](Images/Image_05.jpeg)
```
header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px;
    gap: 15px;
}
```
^ From the original website design I added a gap between the separate headers to give the name, navigation links and theme button more space. This makes it easier for the user to navigate the website and therefore more accessible. `gap: 15px` makes space between the flex items and the existing `dispolay: flex` keeps the header elements arranged in a row. `justify-content: space between` spaces them across the width of the screen 

### Smaller Mobile Layout ###

(https://www.w3schools.com/cssref/atrule_media.php)

In my original design for the website I had already included desktop, tablet and mobile layouts so I decided to add another design for 400 pixels wide or less. This would include smaller phones and would be done by reducing padding and navigation spacing as well as the size of the main heading 

```
@media screen and (max-width: 400px) {

    body {
        padding: 10px;
    }

    header {
        padding: 10px 0;
    }

    nav a {
        margin: 5px;
    }

    .hero {
        padding: 15px 5px;
    }

    h1 {
        font-size: 27px;
    }

    .project {
        padding: 18px;
    }
}
```
^ The `@media` rule applies the styles only when the screen is 400 pixels or less ~ It overrides any original CSS values  

### Responsive Layouts ###

(https://www.w3schools.com/cssref/atrule_media.php)

The previously designed tablet format still applies with 900 pixles or less

```
@media screen and (max-width: 900px) {
    .projects {
        grid-template-columns: repeat(2, 1fr);
    }
}
```
^ This means that the project section only has two columns instead of three ~ For the mobile version it changes the hero section and projects into single-colum layout so that the content can all fit into a narrower screen 

```
@media screen and (max-width: 600px) {
    .hero {
        grid-template-columns: 1fr;
        text-align: center;
    }

    .projects {
        grid-template-columns: 1fr;
    }
}
```

