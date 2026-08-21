# 🌿 Digital Garden — Flipping Card Build Checklist

A gentle, step-by-step path for building the interactive flipping card in a calm, professional way.

> This checklist is meant to guide your thinking, not to hand you the finished answer too early. You are encouraged to write one step at a time and test each small idea before moving forward.

---

## 🪴 The guiding idea

A flipping card is built in layers:

1. HTML gives the card its shape
2. CSS gives the card its style and space
3. CSS gives the card its 3D motion
4. JavaScript adds the click interaction
5. polishing makes it feel professional

Think of it like planting a garden:

- first you prepare the soil
- then you place the roots
- then you let the color bloom

---

## 🌱 Before you begin

Take a slow breath and open your editor.

This is the order I want you to follow:

- write the structure
- give it size
- give it style
- make it flip
- make it react to click
- polish it gently

No rush. One step at a time. ✨

---

## 🧭 Step-by-step checklist

### Step 1 — 🌼 Write the basic HTML structure

Create the card structure first.

Write only the skeleton for now:

```html
<div class="card">
  <div class="card-front">Front</div>
  <div class="card-back">Back</div>
</div>
```

What to check:
- the card exists
- the front and back faces exist
- both are inside the card

Why this matters:
- HTML is the foundation of the card
- without structure, nothing else can be styled properly

---

### Step 2 — 🌞 Center the card on the page

Add a little page styling:

```css
body {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  margin: 0;
}
```

What to check:
- the card sits in the middle of the page
- no default browser margin is pushing things around

Why this matters:
- it gives you a clean working area
- your card becomes easier to preview and test

---

### Step 3 — 🧱 Give the card a fixed size

Now define the main card dimensions:

```css
.card {
  width: 280px;
  height: 380px;
  position: relative;
}
```

What to check:
- width is set
- height is set
- the parent card is now a real box

Why this matters:
- size is the first major visual decision
- without it, the card has no shape

---

### Step 4 — 🧩 Make the two faces overlap

This is where the card starts acting like a real two-sided object.

Write something like:

```css
.card-front,
.card-back {
  width: 100%;
  height: 100%;
  position: absolute;
  inset: 0;
}
```

What to check:
- both faces fill the card
- both sit on top of each other
- they occupy the same space

Why this matters:
- the front and back are supposed to be two sides of the same card
- they need to overlap to flip cleanly

---

### Step 5 — 🧿 Center the text inside the faces

Add this style:

```css
.card-front,
.card-back {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

What to check:
- text sits in the center of each face
- both sides look balanced

Why this matters:
- a card should feel visually tidy and intentional
- centered text helps keep the card clean and readable

---

### Step 6 — 🎨 Add front and back colors

Give each side a different color:

```css
.card-front {
  background-color: red;
}

.card-back {
  background-color: green;
}
```

What to check:
- the two faces are visually different
- you can clearly see which side is active

Why this matters:
- color helps you understand the flip state
- it makes debugging easier

---

### Step 7 — ✨ Add rounded corners and typography

Give the faces a more card-like look:

```css
.card-front,
.card-back {
  border-radius: 12px;
  color: white;
  font-size: 2rem;
}
```

What to check:
- the corners are rounded
- text is readable
- the faces look more polished

Why this matters:
- a card is not just a rectangle
- styling adds identity and comfort

---

### Step 8 — 🌌 Add the 3D environment

Now shift into the 3D world.

Write:

```css
.card {
  perspective: 1000px;
  transform-style: preserve-3d;
  transition: transform 0.6s ease;
}
```

What to check:
- the card has depth
- the card can rotate in 3D space
- the flip is smooth instead of instant

Why this matters:
- without perspective, the card looks flat
- without preserve-3d, the faces lose their depth relationship

---

### Step 9 — 🔄 Create the flip state

Now give the card a state when it is flipped:

```css
.card.flipped {
  transform: rotateY(180deg);
}
```

What to check:
- the card rotates on the Y axis
- the entire card changes orientation

Why this matters:
- this is the visual trigger for the flip
- the class acts like a switch

---

### Step 10 — 🧭 Rotate the back face correctly

Add the backside rotation:

```css
.card-back {
  transform: rotateY(180deg);
}
```

What to check:
- the back is turned the correct way
- the backside faces the viewer when the card flips

Why this matters:
- the back side must be rotated to the opposite direction
- otherwise it will face the wrong way

---

### Step 11 — 👀 Hide the hidden side

This is a very important step.

Add:

```css
.card-front,
.card-back {
  backface-visibility: hidden;
}
```

What to check:
- the hidden face is not visible while facing away
- the flip looks clean and intentional

Why this matters:
- prevents a broken or see-through effect
- keeps the card looking realistic

---

### Step 12 — 🖱️ Add the JavaScript click interaction

Now it is time to make the card respond to the user.

Write:

```js
const card = document.querySelector(".card");

card.addEventListener("click", () => {
  card.classList.toggle("flipped");
});
```

What to check:
- the card is selected successfully
- the event listener is attached
- each click toggles the state class

Why this matters:
- JavaScript is what turns the static card into an interactive object
- this is the moment the card becomes alive

---

### Step 13 — 🌿 Final polish

Once the flip works, add the finishing touches.

Examples of polish:

```css
.card:hover {
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.3);
}
```

Or:

```css
.card:hover {
  transform: translateY(-6px);
}
```

What to check:
- the card feels elevated
- the hover effect is subtle
- the animation still looks clean

Why this matters:
- a polished card feels more intentional
- small details make a big difference in UI design

---

## 🌼 Best professional order to write the code

Here is the editor-friendly version in one compact list:

1. Write the HTML card structure
2. Center the page with CSS
3. Set the card size
4. Make both faces fill the card
5. Center the text inside each face
6. Add face colors
7. Add rounded corners and text styling
8. Add 3D perspective and transition
9. Add the flip state class
10. Rotate the back face
11. Hide the hidden face
12. Add JavaScript click toggle
13. Do the final polish

This is the natural rhythm of frontend work: structure → style → interaction → polish.

---

## 🌷 Gentle reminder

You do not need to write everything perfectly on the first pass.

A professional developer usually does this:

- write a little
- test it
- fix it
- continue

That is how good UI is built.

---

## 🌿 Final note

If you want, later we can turn this into a markdown file with more visual diagrams and examples. For now, this is the clean checklist path.

Take your time, one step at a time, and let the card bloom naturally.
