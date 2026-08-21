# 🌿 Digital Garden — Browser Internals and Runtime Deep Dive

A deeper technical explanation of how a browser turns your HTML, CSS, and JavaScript into a running interface.

> This document goes one layer deeper than the beginner guide. It explains the pipeline, runtime environment, engines, memory model, event loop, rendering steps, and the browser internals involved in turning source code into pixels on the screen.

---

## 1) 🌱 Big idea

A browser is a complex runtime environment.

It is not just a viewer. It is an operating system-like environment for web applications.

When you open a page, the browser performs a long chain of operations:

1. receive source files
2. parse HTML, CSS, and JavaScript
3. build internal models
4. match styles to nodes
5. execute JS in a runtime
6. compute layout
7. render pixels
8. reuse and update the scene when the page changes

This is called the browser execution pipeline.

The browser is composed of many subsystems that work together in near-real time.

---

## 2) 🧩 The browser as a system

A browser is made of multiple cooperating subsystems.

### 2.1) UI shell

This is the visible browser interface:
- address bar
- tabs
- refresh button
- bookmarks
- menus
- window chrome

This is not the web page itself. It is the browser application shell.

---

### 2.2) Browser engine

The browser engine coordinates the core browser mechanisms.

It is responsible for:
- managing the browser process
- coordinating the rendering engine
- coordinating the JS engine
- handling browser-level events and navigation

It acts like the orchestration layer.

---

### 2.3) Rendering engine

The rendering engine is responsible for building and displaying the page.

It reads HTML and CSS and constructs the page representation.

For Chromium-based browsers, this is often Blink.
For Firefox, it is Gecko.
For Safari, it is WebKit.

This engine is responsible for:
- tree generation
- style resolution
- layout
- painting
- compositing

---

### 2.4) JavaScript engine

The JavaScript engine executes the JavaScript code.

Examples:
- V8 in Chrome and Edge
- SpiderMonkey in Firefox
- JavaScriptCore in Safari

The JS engine has several internal stages:
- parsing
- tokenization
- AST generation
- bytecode generation or JIT compilation
- execution

This matters because JavaScript is not run directly as text. It is first turned into something executable.

---

### 2.5) Network stack

The browser has a network subsystem to fetch remote resources:
- HTML files
- CSS files
- JS files
- images
- fonts
- media

This system handles:
- HTTP/HTTPS requests
- DNS resolution
- TCP/TLS handling
- caching
- resource prioritization

---

### 2.6) Storage and security layers

The browser also includes:
- cookie storage
- localStorage
- sessionStorage
- cache
- IndexedDB
- security policies
- same-origin restrictions
- sandboxing

These are important because modern browser behavior is not only rendering — it is also enforcing runtime security boundaries.

---

## 3) 🧠 Runtime environment: what is it?

A runtime environment is the environment in which code runs.

For JavaScript in the browser, the runtime includes:
- the JavaScript engine
- the call stack
- the heap
- the event loop
- task queue/message queue
- callback system
- DOM and Web APIs
- memory management

### 3.1) The call stack

The call stack is a stack data structure used to track function execution.

When JavaScript runs:
- functions are pushed onto the stack
- they are executed one by one
- when done, they are popped

This is why JavaScript is single-threaded for execution in the main thread.

---

### 3.2) The heap

The heap is the memory area used for dynamic allocation.

Objects, arrays, strings, and other data are stored here.

This is not a stack. It is a larger memory region.

---

### 3.3) Event loop

The event loop is a core runtime concept in browsers.

It keeps the browser responsive by coordinating:
- the call stack
- callback queue
- rendering pipeline
- async tasks

JavaScript runs in a single main thread, but the browser can still do work asynchronously through the event loop.

Examples:
- click events
- setTimeout
- fetch requests
- animation frames
- Promise callbacks

When an event occurs, it is queued and processed when the call stack is free.

---

### 3.4) Task queue / message queue

When something asynchronous happens, it is queued.

Examples:
- a click event
- a timer callback
- a network callback
- a Promise callback after resolution

The event loop checks the queue and moves tasks to the call stack when the stack is empty.

---

### 3.5) Web APIs

Browsers provide APIs for JavaScript to interact with the environment.

Examples:
- DOM APIs
- fetch
- setTimeout
- requestAnimationFrame
- localStorage
- AudioContext
- canvas

These are not part of JavaScript itself, but they are exposed to it by the browser runtime.

---

## 4) 🧩 Starting from source code to runtime execution

Here is the deeper algorithm.

### Step 1 — Source files are read

The browser loads the page and fetches:
- HTML
- CSS
- JavaScript
- media assets

This work is done through the networking subsystem and the browser process.

---

### Step 2 — HTML is tokenized

The HTML parser reads the raw text and turns it into tokens.

These tokens become elements, attributes, and text nodes.

The output is a tree-like DOM structure.

---

### Step 3 — The DOM tree is built

Each HTML element becomes a node.

For example:

```html
<div class="card">
  <div class="card-front">Front</div>
  <div class="card-back">Back</div>
</div>
```

becomes a hierarchical structure in memory.

This is the document model used by the browser.

---

### Step 4 — CSS is parsed into CSS rules

The browser reads CSS and builds the CSSOM.

It parses selectors and declarations.

Example:

```css
.card {
  width: 280px;
}
```

is stored with its selector and the property/value pair.

---

### Step 5 — Styles are matched to the DOM

The browser calculates which CSS rules apply to which nodes.

This is a style resolution step.

It creates a computed style for each element.

This is where CSS cascade and specificity matter.

---

### Step 6 — JavaScript is parsed and compiled

When the browser encounters a script, it is handed to the JavaScript engine.

The engine goes through:
- lexical analysis
- parsing
- AST generation
- optimization
- execution

Modern engines often use JIT compilation to optimize hot code paths.

---

### Step 7 — JavaScript executes in the runtime

The JS engine runs code in the runtime environment.

The environment includes:
- call stack
- heap
- scope chain
- closures
- object model
- environment records
- event queue

When your code runs:

```js
const card = document.querySelector(".card");
card.addEventListener("click", () => {
  card.classList.toggle("flipped");
});
```

it interacts with the DOM and browser APIs.

---

### Step 8 — DOM mutations happen

The browser may mutate the DOM as a result of JavaScript.

Example:
- add a class
- remove a class
- update text content
- insert a node

In your card project, the important mutation is:

```js
card.classList.toggle("flipped");
```

This changes the class list on the card element.

---

### Step 9 — The browser schedules a style recalculation

Once the DOM changes, the browser may need to recompute styles.

This is often handled by the style engine.

It checks:
- which selectors match the changed element
- whether any CSS rules changed
- whether layout and painting are affected

---

### Step 10 — Layout is recalculated

If the change affects layout, the browser does a reflow.

This may happen when:
- width or height changes
- position changes
- transforms affect geometry
- fonts or text change
- content size changes

For a 3D flip, transform changes may not require full layout in the same way as width changes, but the browser still performs render updates.

---

### Step 11 — The compositor repaints the frame

The browser creates a new frame of pixels.

It may use the compositor to handle transforms efficiently.

This is the step where the 3D rotation becomes visible to the user.

---

### Step 12 — The browser presents the frame

The final frame is sent to the GPU and displayed.

This is the actual rendering on screen.

At this point, the user sees the flipped card.

---

## 5) 🧠 What runtime environment includes in practice

The browser runtime environment is not only the JS engine.

It includes all of these parts together:

- call stack
- heap
- memory allocator
- GC (garbage collector)
- event loop
- task queue
- microtask queue
- DOM API
- Web APIs
- browser environment objects such as window and document
- rendering and style subsystems

### 5.1) Garbage collection

Memory is managed by the runtime.

Objects that are no longer referenced may be garbage collected.

This prevents memory leaks in long-running web pages.

---

### 5.2) Scope and closures

JavaScript execution depends on:
- lexical scope
- function scopes
- closure behavior
- environment records

This is why code like a click handler can still access variables from an outer scope.

---

### 5.3) Microtasks and macrotasks

JavaScript runtime uses different task queues.

Examples:
- microtasks: Promise callbacks
- macrotasks: click events, timers, network callbacks

This is important when code is time-sensitive or event-driven.

---

## 6) 🧮 The full execution flow in one compact algorithm

Here is the deep version, simplified enough to remember:

1. Browser receives the HTML, CSS, and JS files.
2. HTML parser creates the DOM tree.
3. CSS parser creates the CSSOM tree.
4. Style engine matches CSS rules to DOM nodes.
5. JavaScript engine parses and executes scripts.
6. DOM and CSS state are updated at runtime.
7. Browser creates a render tree.
8. Layout engine computes geometry.
9. Paint engine draws the visual elements.
10. Compositor manages layers and transforms.
11. GPU displays the final pixels.
12. User interaction triggers another event cycle.

This is the full execution model.

---

## 7) 🪴 How this applies to the card flip

The flipping card is a small but excellent example of the browser runtime.

### What happens when you click

1. click event is fired
2. browser queues the event
3. JS callback runs on the main thread
4. class `flipped` is toggled
5. browser recalculates style
6. transform property is applied
7. layout and paint are updated
8. the card rotates visually

This is a perfect demonstration of:
- event loop
- DOM mutation
- CSS cascade
- rendering cycle
- re-paint and transform pipeline

---

## 8) 📈 Flowchart of the deeper browser runtime

```mermaid
flowchart TD
    A[User opens page] --> B[Network loads HTML/CSS/JS]
    B --> C[HTML parser builds DOM]
    C --> D[CSS parser builds CSSOM]
    D --> E[Style engine matches rules]
    E --> F[JS engine parses and executes code]
    F --> G[Runtime environment runs call stack + heap]
    G --> H[DOM/CSS updates happen]
    H --> I[Render tree created]
    I --> J[Layout calculation]
    J --> K[Paint the pixels]
    K --> L[Compositor + GPU display]
    L --> M[User click triggers event]
    M --> N[Event loop schedules callback]
    N --> O[JS toggles class]
    O --> H
```

---

## 9) 🧾 Final glossary of deeper browser internals

### JavaScript engine
The runtime that parses and executes JavaScript.

### V8 / SpiderMonkey / JavaScriptCore
Examples of JavaScript engines.

### Call stack
A stack that tracks active function execution.

### Heap
The runtime memory region for dynamic objects.

### Event loop
The system that manages async work and user events.

### Task queue
A queue for tasks waiting to run.

### Microtask queue
A queue for Promise-related callbacks and similar work.

### DOM
The tree representation of HTML.

### CSSOM
The tree representation of CSS rules.

### Render tree
A combined structure of visual elements and styles.

### Layout engine
The subsystem that calculates geometry and positions.

### Reflow
The recalculation of layout after changes.

### Paint
The drawing phase of the browser pipeline.

### Compositor
The subsystem that manages transformed and layered content.

### GPU
The graphics processor that accelerates rendering and compositing.

### Browser engine
The orchestrator that connects network, rendering, JS, and UI subsystems.

---

## 10) 🌿 Closing thought

The browser is a runtime environment more than a simple page viewer.

It contains:
- parsers
- engines
- memory systems
- event handling
- layout and painting systems
- GPU acceleration
- network layers

When you click your card, you are not just toggling a class. You are triggering a full browser runtime cycle.

That is the deeper story behind every web page.

---

If you want, the next step can be either:
- a shorter cheat-sheet version for memory
- a final visual diagram only
- or a “from process to hardware” version showing how the browser interacts with the operating system and GPU
