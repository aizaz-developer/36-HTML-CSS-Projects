
## Table of Contents

1. [Box Model](#box-model)
2. [Colors in CSS](#colors-in-css)
3. [Fonts in CSS](#fonts-in-css)
4. [Padding vs Margin](#padding-vs-margin)
5. [Border](#border)
6. [Display: Flex](#display-flex)
7. [Hover States](#hover-states)
8. [Media Queries](#media-queries)
9. [Concepts Used](#concepts-used)
10. [How to View](#how-to-view)

---

## Box Model

Every HTML element is a box. Imagine a gift box:
┌─────────────────────────────┐
│          Margin             │  ← Outside space (distance from other boxes)
│   ┌─────────────────────┐   │
│   │       Border        │   │  ← The edge of the box (can be colored)
│   │   ┌─────────────┐   │   │
│   │   │   Padding   │   │   │  ← Inside space (between content and border)
│   │   │  ┌───────┐  │   │   │
│   │   │  │Content│  │   │   │  ← Your text, images, buttons
│   │   │  └───────┘  │   │   │
│   │   └─────────────┘   │   │
│   └─────────────────────┘   │
└─────────────────────────────┘
plain

**Total width** = content width + left padding + right padding + left border + right border + left margin + right margin

### box-sizing: border-box

This is the most important CSS rule. Without it, adding padding makes your box BIGGER than the width you set.

```css
/* BAD: default behavior */
.box {
    width: 300px;
    padding: 20px;
    /* Actual width becomes 340px! Layout breaks. */
}

/* GOOD: with border-box */
.box {
    box-sizing: border-box;
    width: 300px;
    padding: 20px;
    /* Width stays 300px. Padding goes INSIDE. */
}
Always put this at the top of your CSS:
css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
Colors in CSS
There are 3 ways to write colors in CSS:
1. Color Names (easiest)
css
body {
    background-color: black;
    color: white;
}
Only 140 color names exist. Limited choices.
2. HEX Codes (most common)
A 6-digit code starting with #. Each pair represents Red, Green, Blue.
css
body {
    background-color: #0d0d0d;  /* Very dark gray, almost black */
    color: #f5f5f5;              /* Off-white */
}
Table
HEX	Color
#000000	Pure black
#ffffff	Pure white
#ff0000	Pure red
#00ff00	Pure green
#0000ff	Pure blue
#d4af37	Golden (used in this project)
Short HEX: If all 6 digits are pairs (like #ffcc00), you can write #fc0.
3. RGB / RGBA
css
body {
    background-color: rgb(13, 13, 13);     /* Same as #0d0d0d */
    color: rgba(255, 255, 255, 0.8);        /* White with 80% opacity */
}
The a in RGBA is alpha (transparency). 0 = fully transparent, 1 = fully opaque.
Our Color Palette
Table
Purpose	HEX	Why This Color
Page background	#0d0d0d	Deep black — futuristic, reduces eye strain
Navbar background	#141414	Slightly lighter than body — creates subtle separation
Golden accent	#d4af37	Warm gold — premium, futuristic, unique
Light golden	#f0c040	Hover state — slightly brighter for feedback
Body text	#f5f5f5	Off-white — softer than pure white
Muted text	#b0b0b0	Gray for inactive links — less visual noise
Dark text	#0d0d0d	Used ON the golden button for contrast
Fonts in CSS
font-family
Tells the browser which font to use. You provide a fallback stack — if the first font is not installed, it tries the next.
css
body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
Table
Font	Type
Segoe UI	Modern Windows font
Tahoma	Older Windows fallback
Geneva	Mac fallback
Verdana	Web-safe fallback
sans-serif	Generic — browser picks any sans-serif font
Always end with a generic family: sans-serif, serif, or monospace.
font-size
Controls how big the text is.
Table
Unit	What It Means	Example
px	Pixels — fixed size	font-size: 16px;
rem	Relative to root font size (usually 16px)	font-size: 1.5rem; = 24px
em	Relative to PARENT element's font size	font-size: 1.2em;
In this project we use px for simplicity.
font-weight
Controls how thick or thin the text is.
Table
Value	Name	Look
400	Normal	Regular text
500	Medium	Slightly thicker
600	Semi-bold	Button text
700	Bold	Headings, brand name
letter-spacing
Adds space BETWEEN letters. Measured in px.
css
.logo-name {
    letter-spacing: 2px;  /* Each letter gets 2px of extra space */
}
This makes text feel more premium and futuristic.
Padding vs Margin
Both create space. The difference is WHERE the space goes.
Padding
Space INSIDE the element — between the content and the border.
css
.box {
    padding: 20px;        /* 20px on ALL sides */
    padding-top: 10px;    /* Only top */
    padding: 10px 20px;   /* 10px top/bottom, 20px left/right */
}
Padding adds to the background color. If your box has a golden background, the padding area is also golden.
Margin
Space OUTSIDE the element — between this element and its neighbors.
css
.box {
    margin: 20px;         /* 20px on ALL sides */
    margin-bottom: 16px; /* Only bottom */
    margin: 0 auto;      /* 0 top/bottom, equal left/right = CENTERED */
}
Margin is transparent. It does not have a background color.
Visual Difference
plain
With Padding:                    With Margin:
┌──────────────┐                ┌──────────────┐
│              │                │   Content    │
│   Content    │                └──────────────┘
│              │                      ↑
└──────────────┘                transparent gap
   ↑ padding adds                       (margin)
   to background
Shorthand Order
css
padding: 10px;              /* All 4 sides: 10px */
padding: 10px 20px;         /* Top/Bottom: 10px, Left/Right: 20px */
padding: 10px 20px 30px;    /* Top: 10px, Left/Right: 20px, Bottom: 30px */
padding: 10px 20px 30px 40px; /* Top, Right, Bottom, Left (clockwise) */
Border
The edge of the box. You can control its width, style, and color.
css
.box {
    border: 2px solid red;     /* width style color */
}
Border Styles
Table
Style	Look
solid	Single straight line
dashed	Dashed line
dotted	Dotted line
double	Two parallel lines
none	No border
Border Directions
css
border-bottom: 2px solid #d4af37;   /* Only bottom border */
border-top: 1px dashed gray;        /* Only top */
border-left: 3px solid red;         /* Only left */
Transparent Border Trick
We use this for the nav links:
css
.nav-link {
    border-bottom: 2px solid transparent;  /* Invisible, but takes up space */
}

.nav-link:hover {
    border-bottom: 2px solid #d4af37;    /* Now it's visible and golden */
}
Without the transparent border, the text would jump down 2px on hover because the border suddenly appears. The transparent border reserves the space so the layout stays stable.
Display: Flex
Flexbox arranges items in a row or column. It is the easiest way to center things vertically.
Before Flexbox (the old way)
css
/* OLD: vertical centering was a nightmare */
.box {
    height: 100px;
    line-height: 100px;  /* Hack: match line-height to height */
}
With Flexbox (the modern way)
css
.box {
    display: flex;
    align-items: center;      /* Vertical centering — done! */
}
Key Flexbox Properties
css
.container {
    display: flex;                    /* Enable flexbox */
    flex-direction: row;               /* Row (default) or column */
    justify-content: space-between;  /* Horizontal spacing */
    align-items: center;               /* Vertical centering */
    gap: 20px;                        /* Space between items */
}
Table
Property	Controls	Values
justify-content	Horizontal alignment	flex-start (left), center, flex-end (right), space-between, space-around
align-items	Vertical alignment	flex-start (top), center, flex-end (bottom), stretch
gap	Space between items	Any length: 10px, 1rem, etc.
Our Navbar Layout
css
.navbar-box {
    display: flex;
    align-items: center;            /* Logo, links, button vertically centered */
    justify-content: space-between; /* Logo ←——→ links ———→ button */
}
space-between pushes the first item to the left edge and the last item to the right edge. Everything in between spreads out evenly.
Hover States
:hover is a pseudo-class. It applies styles when the mouse is over an element.
css
.link {
    color: gray;          /* Normal state */
}

.link:hover {
    color: goldenrod;     /* Mouse-over state */
}
Our Hover Effects
Nav links:
css
.nav-link {
    color: #b0b0b0;                     /* Gray by default */
    border-bottom: 2px solid transparent; /* Invisible border */
}

.nav-link:hover {
    color: #d4af37;                     /* Turns golden */
    border-bottom: 2px solid #d4af37;  /* Golden underline appears */
}
CTA button:
css
.btn-golden {
    background-color: #d4af37;   /* Golden */
}

.btn-golden:hover {
    background-color: #f0c040;   /* Lighter golden on hover */
}
Logo:
css
.logo {
    opacity: 1;          /* Fully visible */
}

.logo:hover {
    opacity: 0.8;        /* Slightly faded on hover */
}
opacity: 0 = fully invisible. opacity: 1 = fully visible. Anything in between is semi-transparent.
Media Queries
Media queries let you apply CSS only on certain screen sizes. This is called responsive design.
Syntax
css
@media (condition) {
    /* These styles ONLY apply when condition is true */
}
Common Conditions
Table
Condition	Meaning
max-width: 768px	Screen is 768px wide or smaller (phones, small tablets)
min-width: 769px	Screen is 769px wide or larger (desktops, large tablets)
Our Mobile Rule
css
@media (max-width: 768px) {
    .nav-list {
        display: none;   /* Hide the navigation links on small screens */
    }
}
On phones, the middle nav links disappear. Only the logo and "Join the Future" button remain. A full hamburger menu will be built in Project 08.
Concepts Used
Table
#	Concept	Where Used	What It Does
1	box-sizing: border-box	Global reset	Padding stays inside the box width
2	margin: 0 auto	Navbar wrapper	Centers content horizontally
3	max-width	Navbar wrapper	Prevents content from stretching too wide
4	padding	Navbar, button, hero	Creates inside space
5	margin-bottom	Hero heading	Creates space below the heading
6	background-color	Body, navbar, button	Sets background colors
7	color	Text elements	Sets text colors
8	border-bottom	Navbar, nav links	Creates the golden line
9	border-radius	CTA button	Rounds the corners
10	font-family	Body	Sets the font
11	font-size	Logo, links, heading	Controls text size
12	font-weight	Logo, links, button	Controls text thickness
13	letter-spacing	Logo	Adds space between letters
14	text-decoration: none	Links, button	Removes underlines
15	list-style: none	Nav list	Removes bullet points
16	display: flex	Navbar box, logo, list	Arranges items in a row
17	align-items: center	Flex containers	Vertically centers items
18	justify-content: space-between	Navbar box	Pushes items to edges
19	gap	Logo, nav list	Space between flex items
20	:hover	Links, button, logo	Changes style on mouse hover
21	opacity	Logo hover	Fades the logo slightly
22	@media (max-width: 768px)	Nav list	Hides links on small screens