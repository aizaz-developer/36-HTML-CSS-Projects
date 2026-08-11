# 02 — Button Set

A comprehensive collection of CSS buttons demonstrating **pseudo-classes**, **transitions**, **transforms**, and **hover effects**.

---

## Table of Contents

1. [Semantic HTML](#semantic-html)
2. [The `&lt;button&gt;` Element](#the-button-element)
3. [Stacking Multiple Classes](#stacking-multiple-classes)
4. [Transition](#transition)
5. [Transform](#transform)
6. [Box Shadow](#box-shadow)
7. [Cursor](#cursor)
8. [Pseudo-Classes](#pseudo-classes)
9. [Pseudo-Elements](#pseudo-elements)
10. [Positioning](#positioning)
11. [Overflow](#overflow)
12. [Animation & Keyframes](#animation--keyframes)
13. [Linear Gradient](#linear-gradient)
14. [Display: Inline-Flex](#display-inline-flex)
15. [Min-Height: 100vh](#min-height-100vh)
16. [Font-Family: Inherit](#font-family-inherit)
17. [Important](#important)
18. [Pointer-Events](#pointer-events)
19. [Concepts Used](#concepts-used)

---

## Semantic HTML

Semantic HTML means using tags that describe WHAT the content is, not just how it looks.

```html
&lt;!-- BAD: div with a class that describes nothing --&gt;
&lt;div class="header-box"&gt;
    &lt;div class="title"&gt;Button Set&lt;/div&gt;
&lt;/div&gt;

&lt;!-- GOOD: tags that tell the browser this is a header --&gt;
&lt;header&gt;
    &lt;h1&gt;Button Set&lt;/h1&gt;
&lt;/header&gt;

New Tags Used in This Project
Table
Tag	Meaning
<button>	A clickable button
<main>	The main content of the page
<section>	A group of related content
<i>	An icon (when used with Font Awesome)
The <button> Element
<button> is the correct tag for clickable actions. Not <div>, not <a>.
HTML
<!-- RIGHT -->
<button class="btn primary">Click Me</button>

<!-- WRONG -->
<div class="btn primary">Click Me</div>
Why? Because:
Buttons are keyboard-focusable by default (press Tab to reach them)
Buttons can be disabled with the disabled attribute
Screen readers announce them as "button"
HTML
<!-- Disabled button — cannot be clicked -->
<button class="btn primary" disabled>Loading...</button>
Stacking Multiple Classes
You can put MANY classes on one element. They all apply at the same time.
HTML
<button class="btn primary lg pill">Large Purple Pill</button>
Table
Class	What It Does
btn	Base button styles (padding, border, cursor, transition)
primary	Purple background and white text
lg	Bigger padding and font size
pill	Fully rounded corners
CSS reads them left to right. If two classes set the same property, the one that comes later in the CSS file wins.
Transition
transition makes property changes SMOOTH instead of instant.
css
.btn {
    transition: all 0.2s ease;
}
Table
Value	Meaning
all	Animate EVERY property that changes
0.2s	Take 0.2 seconds to complete
ease	Start slow, speed up, then slow down
Without transition, hover effects SNAP:
css
/* BAD: instant color change — looks robotic */
.btn:hover {
    background: red;
}

/* GOOD: smooth fade to red */
.btn {
    transition: all 0.2s ease;
}
.btn:hover {
    background: red;
}
You can also transition specific properties:
css
.btn {
    transition: background 0.3s ease, transform 0.1s linear;
}
Transform
transform moves, scales, rotates, or skews an element WITHOUT affecting other elements around it.
translateY() — Move Up or Down
css
.btn:hover {
    transform: translateY(-2px);   /* Move UP 2 pixels */
}
.btn:active {
    transform: translateY(0);       /* Back to normal when clicking */
}
Table
Function	Direction
translateY(-2px)	Move UP
translateY(2px)	Move DOWN
translateX(-2px)	Move LEFT
translateX(2px)	Move RIGHT
scale() — Grow or Shrink
css
.scale:hover {
    transform: scale(1.08);   /* Grow to 108% of original size */
}
.scale:active {
    transform: scale(0.95);   /* Shrink to 95% when clicked */
}
Table
Value	Result
scale(1)	Normal size
scale(1.5)	1.5x bigger
scale(0.5)	Half size
rotate() — Spin
css
@keyframes spin {
    to { transform: rotate(360deg); }
}
Table
Value	Result
rotate(90deg)	Quarter turn
rotate(180deg)	Upside down
rotate(360deg)	Full circle
Box Shadow
box-shadow adds a shadow behind an element. It takes 4 values:
css
box-shadow: 0 10px 15px rgba(0, 0, 0, 0.1);
/*          ↑   ↑    ↑        ↑
         x-offset y-offset blur color */
Table
Value	Meaning
0	Horizontal offset (0 = centered)
10px	Vertical offset (positive = down)
15px	Blur radius (higher = softer shadow)
rgba(0,0,0,0.1)	Color with 10% opacity
You can stack MULTIPLE shadows:
css
/* 3D button uses TWO shadows */
.btn-3d {
    box-shadow: 
        0 6px 0 #4f46e5,           /* Solid block below */
        0 8px 10px rgba(0,0,0,0.2); /* Soft real shadow */
}
Cursor
cursor changes the mouse icon when hovering over an element.
css
.btn {
    cursor: pointer;   /* Shows a hand icon */
}
Table
Value	Look
pointer	Hand (for clickable things)
not-allowed	Stop sign (for disabled things)
default	Normal arrow
text	I-beam (for text selection)
Pseudo-Classes
Pseudo-classes are keywords that style an element in a specific state.
:hover — Mouse is over the element
css
.btn:hover {
    background: #4f46e5;
    transform: translateY(-2px);
}
:active — Mouse is clicking the element
css
.btn:active {
    transform: translateY(0);   /* Presses back down */
}
:focus-visible — Keyboard focus (Tab key)
css
.btn:focus-visible {
    outline: 3px solid #818cf8;
    outline-offset: 2px;
}
This shows a blue ring when someone uses Tab to navigate. Critical for accessibility.
:disabled — Button cannot be clicked
css
.btn:disabled {
    opacity: 0.5;
    cursor: not-allowed;
    pointer-events: none;
}
Use it in HTML:
HTML
<button class="btn primary" disabled>Cannot Click</button>
Pseudo-Elements
Pseudo-elements create fake elements that don't exist in the HTML.
::before — Adds content BEFORE the element
css
.ripple::before {
    content: '';                    /* Required — creates the element */
    position: absolute;
    top: 50%;
    left: 50%;
    width: 0;
    height: 0;
    background: rgba(255,255,255,0.3);
    border-radius: 50%;
    transform: translate(-50%, -50%);
    transition: width 0.6s ease, height 0.6s ease;
}

.ripple:hover::before {
    width: 300px;
    height: 300px;   /* Expands into a big white circle */
}
::after — Adds content AFTER the element
css
.underline::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background: #6366f1;
    transition: width 0.2s ease;
}

.underline:hover::after {
    width: 100%;   /* Line grows from left to right */
}
Key rule: content: '' is REQUIRED. Without it, the pseudo-element does not exist.
Positioning
position controls HOW an element is placed on the page.
position: relative
The element stays in its normal place, but you CAN move it with top, left, etc.
css
.ripple {
    position: relative;   /* Creates a boundary for absolute children */
}
position: absolute
The element is removed from normal flow and placed relative to its nearest positioned ancestor.
css
.ripple::before {
    position: absolute;
    top: 50%;
    left: 50%;
    /* Positioned at the CENTER of .ripple */
}
Table
Property	Direction
top: 0	Touch the top edge
bottom: 0	Touch the bottom edge
left: 0	Touch the left edge
right: 0	Touch the right edge
top: 50%	Halfway down
left: 50%	Halfway across
Overflow
overflow controls what happens when content is BIGGER than its container.
css
.ripple {
    overflow: hidden;   /* Cuts off anything that goes outside */
}
Table
Value	Result
visible	Content spills out (default)
hidden	Content is clipped/cut off
scroll	Adds scrollbars
auto	Adds scrollbars ONLY when needed
We use overflow: hidden on buttons so the ripple effect doesn't spill outside the rounded corners.
Animation & Keyframes
@keyframes defines an animation. animation applies it.
css
@keyframes spin {
    from { transform: rotate(0deg); }
    to   { transform: rotate(360deg); }
}

.loading::after {
    animation: spin 0.8s linear infinite;
}
Table
Value	Meaning
spin	Name of the keyframes block
0.8s	One full spin takes 0.8 seconds
linear	Constant speed (no easing)
infinite	Loop forever
Linear Gradient
linear-gradient() creates a smooth blend between two or more colors.
css
header {
    background: linear-gradient(135deg, #6366f1 0%, #ec4899 100%);
}
Table
Value	Meaning
135deg	Angle — starts bottom-left, goes to top-right
#6366f1 0%	First color starts at 0% position
#ec4899 100%	Second color ends at 100% position
You can add MORE colors:
css
background: linear-gradient(90deg, red, yellow, green);
Background-Size Trick (Slide Effect)
css
.slide {
    background: linear-gradient(to right, #6366f1 50%, #fff 50%);
    background-size: 200% 100%;     /* Make it TWICE as wide */
    background-position: right bottom;  /* Show the white half */
}
.slide:hover {
    background-position: left bottom;   /* Slide to show purple half */
}
Display: Inline-Flex
inline-flex is like flex, but the container stays inline (doesn't take full width).
css
.btn {
    display: inline-flex;   /* Button only takes needed width */
    align-items: center;    /* Icon + text vertically centered */
    justify-content: center;
    gap: 0.5rem;           /* Space between icon and text */
}
Table
Value	Behavior
block	Takes full width, starts on new line
inline	Takes only needed width, stays in line
flex	Takes full width, uses flexbox inside
inline-flex	Takes only needed width, uses flexbox inside
Min-Height: 100vh
min-height: 100vh ensures the body is AT LEAST as tall as the screen.
css
body {
    min-height: 100vh;
}
Table
Unit	Meaning
px	Pixels — fixed size
%	Percentage of parent
vh	Viewport Height — percentage of screen height
vw	Viewport Width — percentage of screen width
100vh = 100% of the screen height. Even if content is short, the background fills the screen.
Font-Family: Inherit
inherit means "use the same value as my parent."
css
.btn {
    font-family: inherit;   /* Use the body's font */
}
Without this, buttons use the browser's UGLY default font. inherit makes them match the rest of your page.
Important
!important forces a style to OVERRIDE everything else.
css
.btn:disabled {
    transform: none !important;
    box-shadow: none !important;
}
Use !important SPARINGLY. It's a sledgehammer. In this case, we need it because :disabled must block ALL hover effects no matter what.
Pointer-Events
pointer-events: none makes an element ignore ALL mouse actions.
css
.loading {
    pointer-events: none;   /* Cannot click while loading */
}
Table
Value	Result
auto	Normal behavior (default)
none	Mouse clicks pass THROUGH the element
Concepts Used
Table
#	Concept	Where Used	What It Does
1	<button>	All buttons	Semantic clickable element
2	<main>	Page content	Main content area
3	<section>	Each button group	Groups related content
4	Stacking classes	class="btn primary lg"	Combines base + color + size
5	transition	Base .btn	Smooth hover animations
6	transform: translateY()	Hover states	Lifts button up/down
7	transform: scale()	.scale class	Grows/shrinks button
8	transform: rotate()	@keyframes spin	Spins the loading circle
9	box-shadow	Hover states, 3D buttons	Adds depth and elevation
10	cursor: pointer	Base .btn	Shows hand icon
11	:hover	All buttons	Styles when mouse is over
12	:active	All solid buttons	Styles when clicking
13	:focus-visible	Base .btn	Keyboard focus ring
14	:disabled	Disabled buttons	Grays out, blocks clicks
15	::before	Ripple effect	Expanding white circle
16	::after	Shine, underline	Light beam, growing line
17	position: relative	Buttons with effects	Creates positioning boundary
18	position: absolute	Pseudo-elements	Places effect inside button
19	overflow: hidden	Ripple, shine buttons	Clips effects to button edges
20	@keyframes	Loading spinner	Defines rotation animation
21	animation	Loading spinner	Plays the spin animation
22	linear-gradient	Header, gradients, slide	Smooth color transitions
23	background-size	Slide effect	Makes gradient twice as wide
24	background-position	Slide effect	Slides the gradient on hover
25	display: inline-flex	Base .btn	Inline button with centered content
26	gap	Base .btn	Space between icon and text
27	min-height: 100vh	Body	Fills screen height
28	font-family: inherit	Base .btn	Matches page font
29	!important	Disabled state	Overrides hover effects
30	pointer-events: none	Loading, disabled	Blocks mouse interaction
31	border-radius: 9999px	Pill buttons	Fully rounded corners
32	border-radius: 50%	Icon circles	Perfect circle
33	width / height	Icon buttons	Fixed square/circle size
34	opacity	Disabled, header subtitle	Controls transparency
35	border: none	3D, gradient, glow	Removes default border
36	rem units	All spacing	Scales with user's font size
37	box-sizing: border-box	Global reset	Padding stays inside width
38	margin: 0 auto	Container	Centers content
39	max-width	Container	Limits content width
40	padding	Buttons, sections	Inside space
41	margin-bottom	Sections	Space between cards
42	background-color	Buttons, sections	Sets background
43	color	Buttons, text	Sets text color
44	border	Outline buttons	Colored border
45	border-radius	Buttons, cards	Rounds corners
46	font-family	Body	Sets font
47	font-size	Buttons, headings	Text size
48	font-weight	Buttons, headings	Text thickness
49	text-align: center	Header	Centers text
50	line-height	Body	Text line spacing