**Title:** HTML Core Structure & Boilerplate Study Guide
**Subject:** Web Development — Phase 1: HTML Foundations
**Topics:**
  * HTML5 Document Boilerplate (`<!DOCTYPE html>`, `<html>`, `<head>`, `<body>`)
  * Document Metadata and `<title>` Fallback Behavior
  * Semantic Heading Hierarchy (`<h1>` through `<h6>`)
  * Paragraphs (`<p>`), Block-Level Flow, and Whitespace Collapsing
  * Proper Element Nesting Rules
  * Developer Workflow: Chrome DevTools Inspector & MDN Reference
**Summary:** A focused review of HTML's role as a structural markup language, standard HTML5 boilerplate anatomy, semantic heading hierarchy, and browser rendering rules—highlighting two key concepts from your recent QuizFlex review: how browsers collapse extra spaces and line breaks inside elements, and how missing `<title>` tags fall back to the document filename.
**Key Concepts:**
  * **HTML as Structural Markup:** HTML uses opening and closing tags (like `<p>...</p>`) to define the meaning and structure of webpage content, separating structure from CSS styling and JavaScript behavior.
  * **HTML5 Boilerplate Structure:** Every valid HTML page starts with `<!DOCTYPE html>` (a standalone flag telling the browser to use HTML5 rules, with no closing tag) followed by the root `<html>` element containing exactly two direct children: `<head>` and `<body>`.
  * **`<head>` Metadata vs. `<body>` Content:** `<head>` holds behind-the-scenes metadata (like `<title>` and stylesheet links) that does not appear on the main page canvas, while `<body>` holds all visible content (`<h1>`, `<p>`, `<b>`, etc.).
  * **`<title>` Tag & Missing-Title Fallback (Review Focus):** `<title>` goes inside `<head>` and sets the text shown in the browser tab and search engine results. If you omit `<title>`, the browser does **not** pull from `<h1>`—instead, it defaults to displaying the raw file name (such as `index.html`).
  * **Whitespace Collapsing in HTML (Review Focus):** Pressing the spacebar multiple times or hitting Enter/Return inside source code (such as within a `<p>` element) does not create extra spaces or blank lines on screen; browsers collapse consecutive spaces, tabs, and line breaks into a single standard space. Separate paragraphs require separate `<p>` tags.
  * **Semantic Heading Hierarchy (`<h1>`–`<h6>`):** Headings represent document outline levels rather than text sizes. Use at most one `<h1>` per page for the main topic, step down sequentially (`<h2>`, `<h3>`, etc.) without skipping levels, and use CSS when you want to adjust visual font sizes.
  * **Proper Nesting Order:** Elements placed inside other elements must close in reverse order of opening (Last-In, First-Out)—for example, `<p>Welcome to <b>ColtiPedia</b></p>`, never `<p>Welcome to <b>ColtiPedia</p></b>`.
  * **Chrome Inspector & MDN Reference:** Right-clicking an element and choosing **Inspect** lets you view and temporarily test live HTML changes in the browser (which reset on page reload), while searching `<element> MDN` brings up authoritative documentation on permitted tags and usage.
**Vocabulary List:**
  * **Markup Language:** A system of tags used to annotate and structure plain text content so a browser knows how to interpret each part (e.g., HTML).
  * **Boilerplate:** The standardized minimum HTML skeleton (`<!DOCTYPE html>`, `<html>`, `<head>`, `<title>`, `<body>`) required for every valid webpage.
  * **`<!DOCTYPE html>`:** A declaration flag at the very top of an HTML file instructing the browser to render the document using modern HTML5 standards.
  * **Metadata:** Information *about* the webpage (such as its tab title, character encoding, or linked stylesheets) placed inside `<head>` rather than displayed on the page.
  * **Whitespace Collapsing:** The browser behavior of reducing any sequence of multiple spaces, tabs, or newlines in HTML source code down to a single space when rendered.
  * **Block-Level Element:** An element (such as `<p>` or `<h1>`–`<h6>`) that claims its own horizontal block of space and forces subsequent content onto a new line.
  * **Semantic Hierarchy:** Organizing headings (`<h1>` through `<h6>`) by logical outline importance rather than choosing tags for their default font size.
  * **MDN (Mozilla Developer Network):** An open-source, community-maintained documentation resource and reference guide for HTML, CSS, and JavaScript.
**Key Questions:**
  * If you create a valid HTML file named `about.html` with an `<h1>About Me</h1>` inside `<body>` but forget to include a `<title>` element in `<head>`, what text will appear in the browser tab?
  * Why do multiple spaces and Enter key line breaks typed inside a single `<p>` tag render as a single space in the browser, and how do you properly separate two paragraphs of text?
  * What are the only two direct child elements allowed inside the root `<html>` tag, and what role does each play?
  * Why is it bad practice to jump straight from an `<h1>` to an `<h4>` just to make a subheading look smaller?
  * What happens to edits you make directly inside the Chrome DevTools Inspector when you refresh the browser tab?