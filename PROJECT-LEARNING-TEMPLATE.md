# 🌿 Project Learning Template

> A reusable system for learning from small front-end projects.
>
> The idea is simple: build a small project, inspect it closely, explain it in plain English, and test understanding before moving on.

---

## 1) Purpose

This template is for projects that are small enough to understand deeply, but interesting enough to teach real concepts.

The goal is not just to copy code.

The goal is to:

- understand why the code exists
- understand how it works
- explain it clearly
- test understanding with questions
- revise weak areas with simpler explanations

---

## 2) Core learning workflow

### Step 1 — Build the small project

Create a mini project with help from Gemini or another assistant.

Keep it focused on one concept or one feature.

Examples:
- card flip
- modal
- tab switcher
- color picker
- slider
- hover animation

### Step 2 — Open it in VS Code

Inspect the actual code in the editor.

Read the structure carefully.

Ask:
- What is this element doing?
- Why is this class used?
- What event triggers this behavior?
- What changes when the state changes?

### Step 3 — Explain it in plain English

Turn the code into simple language.

Good questions:
- What does this part do?
- Why is it written this way?
- What would happen if I removed it?
- What is the job of this selector or property?

### Step 4 — Test yourself

Use short questions and mini exercises.

Examples:
- What does this CSS rule achieve?
- Why is this class needed?
- What does the click listener do?
- What is the result of toggling the class?

### Step 5 — Fix missing understanding

If the answer is unclear, ask for a slower explanation.

The right question is not:
- “What is the answer?”

The better question is:
- “Please explain this in simple English, step by step.”

### Step 6 — Summarize

At the end of the project, write a short summary.

This helps you keep the learning in memory.

---

## 3) Recommended folder structure

```text
project-name/
├── index.html
├── style.css
├── script.js
├── README.md
├── learning-notes.md
├── self-check-questions.md
├── project-summary.md
└── notes-drafts/
```

---

## 4) File purpose

### index.html

The structure of the page.

This tells you:
- what elements exist
- how the UI is organized
- which content is visible before and after interaction

### style.css

The visual rules.

This tells you:
- how spacing works
- how layout is arranged
- how colors, shadows, transforms, and animation are applied

### script.js

The interaction logic.

This tells you:
- which events are listened to
- when state changes
- how DOM classes or properties are updated

### README.md

A short project description.

Keep it simple and practical.

### learning-notes.md

This is where you record explanations.

Use language like:
- “This class toggles the flipped state”
- “This property creates depth”
- “This event listens for click and updates the DOM”

### self-check-questions.md

Use short challenge questions.

Examples:
- What happens when the button is clicked?
- Why does this rule exist?
- What would break if this class were removed?
- How does this style affect the layout?

### project-summary.md

Write a compact final recap.

This should answer:
- what the project does
- what main concepts it teaches
- what you understood clearly
- what still needs review

---

## 5) The question style that works best

Use questions that force explanation, not just recognition.

### Good questions

- What does this selector do?
- Why is `position: relative` used here?
- What is the role of this class in the DOM?
- Why does this transform create the effect?
- What happens step by step when the user clicks?
- Explain this in plain English.

### Weak questions

- Is this CSS correct?
- What does this property mean?
- Can you just tell me the answer?

The goal is not to guess.

The goal is to understand.

---

## 6) How to use this with Gemini or Copilot

This is the best workflow:

1. Build the project together
2. Open it in the editor
3. Ask me to explain one small section at a time
4. Ask me verification questions
5. Review and re-explain weak points
6. Write your own summary in your own words

This keeps the learning active.

---

## 7) Best learning pattern

### Use this formula

Project → Inspect → Explain → Question → Verify → Summarize

This is better than:

- reading finished code once
- copying it without understanding
- jumping to the next project too quickly

---

## 8) Example of a project review cycle

```text
Project: card flip

1. Understand the HTML structure
2. Understand the CSS classes and transforms
3. Understand the click event and class toggle
4. Explain each part in plain English
5. Answer questions about state and effect
6. Write summary of what happened
```

---

## 9) What to focus on during review

When you review a project, pay attention to:

- structure
- state changes
- events
- CSS properties
- classes and selectors
- layout behavior
- interaction flow
- visual effect vs code logic

These are the real building blocks of web development.

---

## 10) The success rule

A project is “done” when you can explain:

- what the project does
- how the structure supports it
- how the styles create the effect
- how the JavaScript drives the interaction
- what would happen if a piece were removed

If you cannot explain it, you are not done yet.

---

## 11) Gentle reminder

This is not about memorizing code.

This is about understanding how the browser and code work together.

The best projects are the small ones because they reveal the foundations clearly.

Once you know the pattern, you can repeat it with every project.

---

## 12) Final template checklist

Use this checklist for every new project:

- [ ] Build the project
- [ ] Inspect all files in VS Code
- [ ] Identify the structure
- [ ] Identify the styles
- [ ] Identify the interaction logic
- [ ] Explain each part in plain English
- [ ] Ask self-check questions
- [ ] Fix weak explanations
- [ ] Write a project summary
- [ ] Move to the next project

---

## 13) Closing thought

The best way to learn front-end code is not to consume it passively.

It is to build small things, inspect them, explain them, and test yourself.

That is the method.

And this template gives you a repeatable way to do it.
