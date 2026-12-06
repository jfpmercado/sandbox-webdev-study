# Coding Exercise 1.3: Building a Semantic Developer Study Log

## Goal

Build a semantic HTML5 study-log page from scratch using Emmet shortcuts, structural page landmarks (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`), block vs. inline containers (`<div>` and `<span>`), `<figure>` captions, assorted formatting tags, and HTML entity codes—then verify block vs. inline layout flow in Chrome DevTools.

## Step 1: Set Up Your Workspace

1. Inside your `sandbox-webdev-study` repository, create a new subfolder named `mini-topic-1-3`.

2. Inside `mini-topic-1-3`, create a new file named `dev-notes.html` with the standard HTML5 boilerplate (`!` + `Tab`).

3. Open `dev-notes.html` in Chrome using **Live Server**.

## Step 2: Scaffold the Header & Navigation with Emmet

Instead of typing every tag manually, practice using **Emmet** inside `<body>`:

1. Type the following Emmet abbreviation and press `Tab`:

   ```text
   header>h1{Full-Stack Study Log}+nav>ul>li*3>a
   ```

2. Update the three generated `<a>` links inside `<nav>` so your mini-site stays connected across folders:

   * Link 1: `href="../roadmap.html"` → `Full-Stack Roadmap`

   * Link 2: `href="../mini-topic-1-1/profile.html"` → `Dev Profile`

   * Link 3: `href="#resources"` → `Study Resources` (an in-page anchor jump!)

3. Also add a link to `mini-topic-1-3/dev-notes.html` inside your root `roadmap.html` so you can navigate to this new page easily.

## Step 3: Structure Primary vs. Tangential Content with Semantic Landmarks

Below `</header>`, add a `<main>` element to hold the core content of the page, organized into these semantic parts:

1. **Primary Composition (`<article>` with Two `<section>` Blocks):**

   * Inside `<main>`, create an `<article>` for today's study entry (`<h2>Phase 1 Recap: HTML5 Semantics & Structure</h2>`).

   * Divide the `<article>` into two thematic `<section>` elements (for example, `<h3>Why Semantic Landmarks Matter</h3>` and `<h3>Block vs. Inline Flow</h3>`), separated by a thematic `<hr>` break.

2. **Tangential Sidebar (`<aside>`):**

   * Still inside `<main>` (or right alongside `<article>`), add an `<aside id="resources">` element for tangential reference links (such as `<h3>Quick Reference Links</h3>` with a `<ul>` linking to MDN HTML Elements and the WHATWG HTML Spec).

   * *Why this matters:* Notice how `<nav>` holds your main site navigation, `<main>` wraps the page's primary content, and `<aside>` isolates indirectly related reference links.

## Step 4: Practice `<div>` vs. `<span>`, `<figure>`, Entities & Assorted Tags

Inside your `<article>` sections, include each of the following:

1. **Inline `<span>` vs. Block `<div>`:**

   * Inside a `<p>` sentence, wrap a single keyword or status label in a `<span>` (for example, `<span>HTML5 Standard</span>`) so it can be targeted later in CSS without breaking the sentence onto a new line.

   * Create a short callout note grouped inside a `<div>` (containing a `<p>`) to see how `<div>` claims its own full-width horizontal block.

2. **Captioned Media (`<figure>` & `<figcaption>`):**

   * Wrap an `<img>` element (with valid `src` and descriptive `alt`) inside a `<figure>` tag, and add a `<figcaption>` describing the image right below it.

3. **HTML Entity Codes (`&lt;`, `&gt;`, `&amp;`):**

   * Write a `<p>` explaining how HTML tags work by displaying literal angle brackets and an ampersand on screen—for example, showing `&lt;nav&gt; &amp; &lt;main&gt;` without confusing VS Code or the browser parser.

4. **Assorted Formatting Elements (`<br>`, `<sup>`, `<sub>`):**

   * Inside one `<p>`, write a short 2–3 line developer motto or haiku using `<br>` at the end of each line so it stays grouped as a single paragraph while breaking at exact lines.

   * Include at least one `<sup>` (such as a footnote marker `<sup>[1]</sup>`) and one `<sub>` (such as `H<sub>2</sub>O` or `Base<sub>2</sub>`).

## Step 5: Add a Semantic `<footer>` & Inspect in DevTools

1. Below `</main>`, add a `<footer>` element containing a `<p>` with the copyright entity `&copy;` (for example, `&copy; 2026 John Francis Mercado — Full-Stack Web Dev Study Log`).

2. Open **Chrome DevTools (`Inspect`)** and hover over your `<span>` vs. your `<div>` and `<section>` tags to verify the difference between inline highlights and full-width block highlights.

3. Run **Format Document** (`Shift + Alt + F` / `Shift + Option + F`) in VS Code and push your work to GitHub.

## How to Submit

When everything renders cleanly and links back and forth in Chrome, **paste your `dev-notes.html` code (and updated `roadmap.html` if edited) into the chat** for review!