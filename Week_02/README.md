# Week 02: The Anatomy of a Web Page Part 02

## Week 02 Task
Task: Use hyperlinks in a creative/artistic context

Create a mini-website that uses hyperlinks in an artistic way. Think about how we can use hyperlinks as a tool for expression. For example:

redirects in an infinite loop, 
write a poem using hyperlinks, or create an archive for resources,
an interactive text-based / RPG game,
a non-linear novel or story,
a mini compendium of knowledge on a selected topic.
feel free to explore more creative potentials of hyperlinks. 
Optional:

Make an artistic map-visualisation of the space created through hyperlinks (any medium).

What is a sitemap: Wikipedia article

Sitemap of Wikipedia

Note: your map can be different from this!
Resources:

On HTML:
HTML Glossary
Semantic HTML
Website Structure
HTML semantic elements (header, nav, section, footer..)
How to create links
CSS:

CSS Specificity explained - on selectors & styling hierarchy (13.5 min YouTube video)
On Hyperlinks: 

Hyperlinks
Hyperlink Maximalism
On the web and artistic practices:

Abstract Browsing 2016 PDF by Rafaël Rozendaal (Abstract Browsing plug in)
Works by Rafaël Rozendaal 
My website is a shifting house next to a river of knowledge. What could yours be?

## Week 02 Task

**Task: Use hyperlinks in a creative/artistic context**

For this task, I created a mini-website that uses hyperlinks as an artistic tool. I chose to use a poem by Annie Finch called *Samhain* and explored how hyperlinks can be integrated into poetry to create an interactive and non-linear reading experience.

My website is titled A Seam in the Darkness. I divided the poem into four sections and used clickable words to connect different parts of the writing. The final hyperlink returns the reader to the beginning, creating a continuous loop.

## The Code (index.html)

### 1. Setting up the webpage

```html
<!DOCTYPE html>
<html>

<head>
    <title>A Seam in the Darkness</title>
    <link rel="stylesheet" href="style.css">
</head>
```

`<!DOCTYPE html>` declares that the document uses HTML5. The `<html>` tag opens the document, while `<head>` contains information about the webpage. The `<title>` sets the browser tab name, and `<link>` connects the external CSS file to the HTML document.

### 2. Main heading

```html
<body>

    <h1>A Seam in the Darkness</h1>

    <p>A poem by Annie Finch, explored through hyperlinks</p>
```

The `<body>` element contains all visible webpage content. The `<h1>` creates the main title, while the `<p>` introduces the poem and explains the concept of the website.

### 3. First section – The Leaving Leaves

```html
<section id="shore">

    <h2>The Leaving Leaves</h2>

    <p>
        In the season leaves should love,
        since it gives them leave to move
        through the <a href="#water">wind</a>,
        towards the ground
    </p>

</section>
```

The `<section>` element groups together the first part of the poem, while `id="shore"` gives it a unique identifier for hyperlink navigation. The `<h2>` creates the section heading and `<p>` contains the poem. The `<a href="#water">` element makes the word "wind" clickable and links it to the next section.

### 4. Second section – The Veil

```html
<section id="water">

    <h2>The Veil</h2>

    <p>
        Now when dying grasses veil
        earth from the sky in one last pale
        wave, as autumn dies to bring
        <a href="#boat">winter</a> back,
        and then the spring,
        we who die ourselves can peel
        back another kind of veil
    </p>

</section>
```

I created a second section and assigned it the ID `water` so that the previous hyperlink has a destination. The `<h2>` and `<p>` elements organise the heading and poem text. The anchor tag makes "winter" clickable and links it to the third section using `href="#boat"`.

### 5. Third section – The Ancestors

```html
<section id="boat">

    <h2>The Ancestors</h2>

    <p>
        Tonight at last I feel it shake.
        I feel the nights stretching away
        thousands long behind the days
        till they reach the darkness where
        all of me is ancestor.

        I move my hand and feel a touch
        move with me, and when I brush
        my own mind across another,
        I am with my
        <a href="#farbank">mother's mother</a>.
    </p>

</section>
```

The third section represents the connection between the speaker and previous generations. Its ID is `boat`, allowing the previous hyperlink to navigate to it. I used another anchor tag to make "mother's mother" clickable, connecting the reader to the fourth section.

### 6. Fourth section – The Gift

```html
<section id="farbank">

    <h2>The Gift</h2>

    <p>
        Arms that carry answers for me,
        intimate, a waiting bounty.
        "Carry me." She leaves this trail
        through a shudder of the veil,
        and leaves, like amber where she stays,
        a gift for her perpetual
        <a href="#shore">gaze</a>.
    </p>

</section>
```

The final section uses the ID `farbank` to identify its location within the webpage. The final hyperlink on the word "gaze" connects back to the first section using `href="#shore"`. This creates a continuous loop through the poem.

### 7. Closing the webpage

```html
<p>
    <a href="#shore">Return to the beginning</a>
</p>

</body>
</html>
```

The final paragraph contains a link that allows the reader to return to the beginning of the poem. The closing `</body>` and `</html>` tags finish the visible content and close the HTML document.

## The Code (style.css)

### 1. Smooth scrolling

```css
html {
    scroll-behavior: smooth;
}
```

The `html` selector targets the entire webpage. The `scroll-behavior` property makes movement between hyperlink destinations smoother rather than jumping immediately to another section.

### 2. Body styling

```css
body {
    background-color: lightblue;
    color: darkblue;
    font-family: Georgia, serif;
    font-size: 18px;
    text-align: center;
}
```

The `body` selector controls the overall appearance of my webpage. I used a light blue background and dark blue text to create a visual atmosphere that complements the themes of nature and darkness within the poem. The `font-family` property sets Georgia as the typeface, while `font-size` sets the default text size to 18 pixels. `text-align: center` positions the text centrally.

### 3. Main heading

```css
h1 {
    font-size: 45px;
    color: darkblue;
    font-style: italic;
}
```

The `h1` selector targets the main title. I increased its font size to 45 pixels and used dark blue to make it stand out. The `font-style: italic` property creates a more poetic appearance.

### 4. Subheadings

```css
h2 {
    font-size: 25px;
    color: teal;
}
```

The `h2` selector targets all four poem headings. I used a 25-pixel font size and teal colouring to distinguish the section headings from the main title and paragraph text.

### 5. Paragraph styling

```css
p {
    font-size: 18px;
    color: darkblue;
    line-height: 1.6;
}
```

The `p` selector controls the poem's paragraph text. I set the font size to 18 pixels and the colour to dark blue. The `line-height: 1.6` property increases the vertical spacing between lines, improving readability.

### 6. Section styling

```css
section {
    background-color: white;
    margin: 20px;
    padding: 30px;
    min-height: 100vh;
}
```

The `section` selector applies styling to all four poem sections. I used a white background to separate the writing from the blue page background. The `margin` property creates space outside each section, while `padding` adds space inside it. I added `min-height: 100vh` to make each section at least the height of the browser window, creating the effect of separate screens.

### 7. Hyperlink styling

```css
a {
    color: teal;
    font-weight: bold;
}
```

The `a` selector targets all hyperlinks. I changed their colour to teal and made them bold so that the clickable words are visually distinct from the rest of the poem.

### 8. Hyperlink hover effect

```css
a:hover {
    color: darkorange;
}
```

The `a:hover` selector changes the appearance of a hyperlink when the reader moves their mouse over it. I used dark orange to provide visual feedback and make the interactive element more noticeable.

## Changes Made

The main development involved replacing my original poem about a sampan with Annie Finch's poem *Samhain*. I changed the website title to "A Seam in the Darkness" and introduced four new section headings: The Leaving Leaves, The Veil, The Ancestors and The Gift. These headings reflect the different themes and progression of the poem.

I kept the same HTML structure but changed the written content and integrated hyperlinks into selected words. I used unique section IDs to create destinations for each clickable word, allowing the reader to move between different parts of the poem. The final hyperlink connects back to the beginning, creating a continuous loop.

I also kept the blue colour scheme and Georgia typography in my CSS. I used full-screen section heights with `min-height: 100vh` and smooth scrolling to make the navigation feel more like travelling between separate screens.

Original Design             |  Improved Design
:-------------------------:|:-------------------------:
![alt text](Images/image_01.jpeg)  | ![alt text](Images/image_02.jpeg)

Overall, the final website explores hyperlinks as an artistic and expressive tool rather than simply using them for website navigation. The reader becomes part of the poem by interacting with selected words and following their own journey through the text.