# 🌿 Digital Garden — How the Browser Turns Your Code Into a Flipping Card

A gentle walkthrough of what happens behind the scenes when you write HTML, CSS, and JavaScript and then open the page in the browser.

> This is not just “code runs.” It is a whole pipeline: parse → build structure → match styles → execute JS → calculate layout → paint pixels → display the final result.

---

## 1) 🌱 Big idea

When you open a web page, the browser does not magically understand your code.

It performs a series of internal steps:

1. reads your files
2. turns them into data structures
3. matches CSS rules to HTML elements
4. executes JavaScript
5. calculates layout
6. paints pixels to the screen
7. updates the page when the DOM changes

This process is called the browser rendering pipeline.

The browser is built from several important parts working together.

---

## 2) 🧩 The browser architecture: the main pieces

A browser is not a single machine. It is a system made of several layers.

### 2.1) Browser engine

The browser engine is the core system that coordinates everything.

It is responsible for:
- loading pages
- handling network requests
- managing the browser UI
- coordinating the rendering engine and JavaScript engine

In simple English:

> The browser engine is the manager that makes all the parts work together.

---

### 2.2) Rendering engine

The rendering engine is the part that builds what the user sees.

It handles:
- HTML parsing
- CSS parsing
- DOM creation
- CSSOM creation
- layout calculation
- painting

This is the part most relevant to your flipping card project.

---

### 2.3) JavaScript engine

The JavaScript engine executes JS code.

Examples:
- Chrome uses V8
- Firefox uses SpiderMonkey
- Safari uses JavaScriptCore

This engine:
- reads JavaScript
- compiles it to machine code or bytecode
- executes it
- updates the DOM when needed

So when you do:

```js
card.classList.toggle("flipped");
```

the JavaScript engine is the part that performs that action.

---

### 2.4) Parser

A parser reads the source code and turns it into a structure the browser understands.

There are different parsers:
- HTML parser
- CSS parser
- JS parser

For example:

- the HTML parser reads your markup and creates the DOM tree
- the CSS parser reads your styles and creates the CSSOM tree

A parser does not “guess” meaning. It follows the language rules strictly.

---

### 2.5) DOM (Document Object Model)

The DOM is the browser’s internal representation of your HTML.

It is like a tree of nodes:

- html
- head
- body
- div
- card
- card-front
- card-back

The browser creates the DOM from HTML.

This is the structure the browser uses to work with the page.

---

### 2.6) CSSOM (CSS Object Model)

The CSSOM is the browser’s internal representation of your CSS.

It is the CSS version of the DOM.

The browser reads all CSS rules and stores them in a structure it can match against HTML elements.

---

### 2.7) Layout engine

The layout engine calculates where every element should be placed on the screen.

It decides:
- width
- height
- position
- spacing
- stacking order

This is where CSS properties like:
- width
- height
- position
- left
- top
- transform
- display
- justify-content

start to matter visually.

---

### 2.8) Paint pipeline

After layout, the browser paints the pixels to the screen.

This includes:
- drawing backgrounds
- drawing text
- drawing shapes
- drawing borders
- drawing transforms

For a card flip, painting includes the 3D transform applied to the card and its faces.

---

### 2.9) Compositor and GPU

Once the browser has painted the page, it may combine layers and send them to the GPU.

The compositor is responsible for:
- stacking layers
- handling transforms efficiently
- reducing unnecessary repaints

This is why CSS transforms can feel smooth and efficient.

---

## 3) 🧠 Step-by-step algorithm: from writing code to showing the page

This is the full algorithm in sequence.

### Step 1 — You write the source code

You create files like:
- HTML file
- CSS file
- JavaScript file

For example, your code might look like this:

```html
<div class="card">
  <div class="card-front">Front</div>
  <div class="card-back">Back</div>
</div>
```

```css
.card {
  width: 280px;
  height: 380px;
  position: relative;
  perspective: 1000px;
}
```

```js
const card = document.querySelector(".card");
card.addEventListener("click", () => {
  card.classList.toggle("flipped");
});
```

---

### Step 2 — The browser loads the page

When you open the page, the browser starts loading the document.

It may fetch:
- the HTML file
- linked CSS files
- linked JS files
- images and other assets

This is the network layer doing its job.

---

### Step 3 — HTML parsing begins

The browser reads the HTML text and creates the DOM tree.

It does this in order:
- tokenize the input
- create elements
- create text nodes
- build parent-child relationships

So this:

```html
<div class="card">
  <div class="card-front">Front</div>
  <div class="card-back">Back</div>
</div>
```

becomes a structure in memory.

---

### Step 4 — CSS is discovered and parsed

The browser sees CSS rules in:
- `<style>` tags
- linked CSS files

It parses the CSS into the CSSOM.

The CSSOM contains rules like:
- `.card`
- `.card-front`
- `.card-back`
- `.card.flipped`

---

### Step 5 — The browser matches CSS to HTML elements

The browser connects CSS rules to DOM nodes.

This is called style matching.

For example:
- the `.card` rule matches the card element
- the `.card-front` rule matches the front face
- the `.card-back` rule matches the back face

This gives each element a computed style.

---

### Step 6 — JavaScript is loaded and executed

The browser parses the script.

The JavaScript engine runs it.

When it executes:

```js
card.classList.toggle("flipped");
```

it modifies the DOM by adding or removing the class `flipped`.

This causes a new browser state.

---

### Step 7 — The browser builds the render tree

The browser combines:
- DOM tree
- CSSOM
- visual style information

This produces the render tree.

The render tree contains only elements that will be displayed.

It does not include invisible elements like script tags or some hidden content.

---

### Step 8 — The browser calculates layout

Now the layout engine calculates where each element should go.

It answers questions like:
- how wide is the card?
- where is it on the page?
- how tall is the card?
- where should the front and back faces appear?
- how does rotation affect their position?

This step is often called layout or reflow.

---

### Step 9 — The browser paints the pixels

After layout, the browser paints the page.

This includes:
- background color
- borders
- text
- gradients
- transformed elements

For the flipping card, one important thing happens here:
- the card rotates in 3D
- the front and back faces are painted with transforms
- the hidden side is not shown

---

### Step 10 — The compositor handles layers and transforms

The compositor takes the painted elements and manages how they are displayed.

This is where animations like `rotateY()` become smooth.

It helps with:
- GPU acceleration
- efficient animation updates
- less repeated painting

---

### Step 11 — The final frame is shown on screen

The browser displays the final pixels to the user.

At this point, the user sees:
- the card on the page
- the front side initially visible
- the card turning when clicked

---

### Step 12 — User interaction triggers another update

When the user clicks, the browser does a new cycle:

1. click event occurs
2. JavaScript handler runs
3. class is added or removed
4. browser recalculates styles
5. layout may change
6. paint occurs again
7. updated frame is shown

This is how the card flips.

---

## 4) 🪴 What happens specifically with your flipping card

This project is a perfect example of the browser pipeline in action.

### HTML step
The browser reads:

```html
<div class="card">
  <div class="card-front">Front</div>
  <div class="card-back">Back</div>
</div>
```

and creates the DOM tree.

---

### CSS step
The browser reads styles like:

```css
.card {
  perspective: 1000px;
  transform-style: preserve-3d;
}

.card.flipped {
  transform: rotateY(180deg);
}
```

It stores them in the CSSOM and matches them to the element.

---

### JavaScript step
When the click happens:

```js
card.classList.toggle("flipped");
```

the DOM changes, and the browser recomputes styles and repaints.

---

### Render step
The browser calculates:
- card size
- face positions
- transform angles
- hidden face visibility
- final screen placement

Finally, the browser paints the result and your card appears flipped.

---

## 5) 🧭 Flowchart

```mermaid
flowchart TD
    A[Write HTML, CSS, JS] --> B[Browser loads the page]
    B --> C[HTML parser creates DOM]
    C --> D[CSS parser creates CSSOM]
    D --> E[Style matching and computed styles]
    E --> F[JavaScript engine executes JS]
    F --> G[DOM and CSS updates]
    G --> H[Render tree created]
    H --> I[Layout calculation]
    I --> J[Paint stage]
    J --> K[Compositing and GPU rendering]
    K --> L[Final page shown to user]
    L --> M[User clicks card]
    M --> N[JS toggles class]
    N --> O[Browser re-renders]
    O --> L
```

---

## 6) 🧪 A more technical but still plain-English timeline

Here is the lifecycle in one sentence:

> The browser reads your source code, builds a document model, matches styles, runs JavaScript, computes the page layout, paints pixels, and then refreshes the view whenever the state changes.

That is the heart of web rendering.

---

## 7) 📚 Final glossary of the main browser parts

### Browser engine
The central system that manages the browser and coordinates all subsystems.

### Rendering engine
The part that parses HTML and CSS and displays the page.

### JavaScript engine
The part that executes JavaScript code.

### Parser
A code reader that turns source text into a structured form.

### DOM
The browser’s in-memory tree representation of the HTML page.

### CSSOM
The browser’s in-memory representation of the CSS rules.

### Layout engine
The part that calculates exact element positions.

### Reflow
The process of recalculating layout when content or styles change.

### Paint
The process of drawing the page to pixels.

### Compositor
The part that combines layers and handles smooth visual updates.

### GPU
The graphics processor, used for fast rendering and animation.

### Event loop
The system that handles user interaction, callbacks, and rendering work.

### Network layer
The part responsible for downloading HTML, CSS, JS, and images.

---

## 8) 🌷 Final thought

The browser is not just “showing HTML.”

It is a full engine that:
- reads your code
- builds internal models
- matches rules
- executes scripts
- computes layout
- paints the page
- responds to interactions

This is the reason a small flipping card can feel so rich and interactive.

You are not just writing code. You are coordinating a whole rendering system.

---

## 9) 🌿 Tiny summary

The browser pipeline is roughly:

HTML → DOM → CSS → CSSOM → render tree → layout → paint → compositor → screen

and when JavaScript changes the DOM, the cycle repeats.

That is the full story behind the card flip.

---

If you want, the next natural step is to turn this into a more condensed “cheat sheet” version or a visual one-page diagram for quick review.
