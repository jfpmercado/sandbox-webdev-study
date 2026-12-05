# Coding Exercise 1.1: Your First Structured HTML Page

## Goal
Build a valid, well-structured HTML5 page from scratch in VS Code using proper boilerplate, semantic heading levels, separate paragraphs, and nested inline tags—then verify the live structure using Chrome DevTools.

---

## Step 1: Set Up Your Workspace
1. Create a new folder on your computer for your practice work (for example, `html-foundations`).
2. Open that folder in **VS Code** and create a new file named `profile.html`.
3. Launch the file in your browser using **Live Server**.

---

## Step 2: Build the Page Requirements
Create a short **Developer Profile** (or a mini-wiki page about any topic you enjoy) that meets all of these requirements:

1. **Valid HTML5 Boilerplate:**
   * Include the HTML5 doctype declaration at the very top, followed by the root `<html>` element with one `<head>` and one `<body>`.
   * *Tip:* Try typing the boilerplate manually once to build muscle memory before relying on `!` + `Tab`.

2. **Browser Tab Title (`<title>`):**
   * Place a descriptive `<title>` inside `<head>` (for example, `Alex - Dev Profile`).
   * *Quick experiment:* Save and check the browser tab, then temporarily delete the `<title>` tag and save again to see the filename fallback behavior firsthand—then add `<title>` back.

3. **Semantic Heading Hierarchy:**
   * Add **one** `<h1>` at the top of `<body>` for the main title of your page.
   * Add **two** `<h2>` subheadings for major sections (such as `About Me` and `Learning Goals`).
   * Under your second `<h2>`, add **two equal subtopics** using the proper next heading level (`<h3>`), without skipping any levels.

4. **Separate Paragraphs & Whitespace Behavior:**
   * Under your `About Me` section, write **two separate paragraphs** of text.
   * Make sure they render as two distinct paragraph blocks on screen rather than collapsing into one continuous block of text.

5. **Properly Nested Inline Tag:**
   * Inside one of your paragraphs, highlight an important word or phrase with `<b>...</b>`, making sure the inner `<b>` tag closes *before* the outer `</p>` tag.

---

## Step 3: Inspect in Chrome DevTools
1. In Chrome, right-click your main heading and choose **Inspect**.
2. Confirm that `<!DOCTYPE html>`, `<head>`, `<title>`, `<body>`, and all of your headings and paragraphs appear properly nested in the Elements panel.
3. Double-click any text inside the Inspector, edit it temporarily, and reload the page to confirm that Inspector changes reset on refresh.

---

## How to Submit
When your page looks right in the browser, **copy and paste your `profile.html` code into the chat**. I will review your structure and give you feedback before we move on to **Mini-Topic 1.2 (Lists, Links & Images)**!