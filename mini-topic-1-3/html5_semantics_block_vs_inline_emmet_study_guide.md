**Title:** HTML5 Semantics, Block vs. Inline & Emmet Study Guide
**Subject:** Web Development — Phase 1: HTML Foundations
**Topics:**
  * Semantic Page Landmarks (`<nav>`, `<main>`, `<aside>`, `<header>`, `<footer>`, `<section>`, `<article>`)
  * Screen Reader Accessibility and SEO Benefits
  * Block-Level vs. Inline Elements (`<div>` and `<span>`)
  * Assorted Formatting Elements (`<br>`, `<hr>`, `<sub>`, `<sup>`) and HTML Entity Codes
  * HTML5 as an Evolving Specification
  * VS Code Emmet Abbreviations

**Summary:** A focused review of HTML5 semantic elements, block vs. inline layout flow, reserved character entities, and VS Code Emmet shortcuts—reinforcing your 9/10 mastery across Emmet, entity codes, and inline/block containers while clarifying how `<nav>`, `<main>`, and `<aside>` separate site navigation, primary content, and tangential sidebars.

**Key Concepts:**
  * **Semantic Landmarks — `<nav>`, `<main>`, and `<aside>` (Review Focus):** Use `<nav>` specifically for primary navigation link blocks, `<main>` for the dominant, unique content of the page (excluding repeated headers, footers, or sidebars), and `<aside>` for tangential or indirectly related content such as a "Related Links" sidebar or callout box.
  * **Page & Composition Landmarks (`<header>`, `<footer>`, `<section>`, `<article>`):** `<header>` holds introductory content, `<footer>` holds closing metadata or links, `<section>` groups standalone thematic content, and `<article>` wraps self-contained, independently reusable compositions (which can also contain their own nested `<header>`, `<footer>`, or `<figure>` with `<figcaption>`).
  * **Why Semantic Markup Matters:** Replacing generic `<div>` containers with meaningful semantic tags makes code easier for developers to scan, helps search engines identify key page regions, and populates a **Landmarks** menu in screen readers (such as macOS VoiceOver) so users can jump straight to navigation or main content.
  * **Block vs. Inline Flow (`<div>` vs. `<span>`):** Block-level elements (like `<div>`, `<p>`, and `<section>`) take up the full horizontal width and start on a new line, whereas inline elements (like `<span>`, `<a>`, `<sub>`, and `<sup>`) stay inside the horizontal flow of surrounding text without forcing line breaks.
  * **Assorted Elements (`<br>`, `<hr>`, `<sub>`, `<sup>`):** Use `<br>` for deliberate line breaks within a single block (such as poetry), `<hr>` for a thematic horizontal break, `<sub>` for subscript text below the baseline (such as `H<sub>2</sub>O`), and `<sup>` for superscript text above the baseline (such as citation links `<sup>[1]</sup>`).
  * **HTML Entity Codes:** Special `&name;` sequences safely render characters reserved by HTML syntax (`&lt;` for `<`, `&gt;` for `>`, `&amp;` for `&`) as well as symbols that are difficult to type directly on a keyboard.
  * **HTML5 as an Evolving Standard:** HTML5 is not a separate software package you download or install; it is an evolving specification implemented directly by web browser vendors.
  * **Emmet Shortcuts in VS Code:** Emmet expands shorthand abbreviations into HTML markup when pressing `Tab`—using `>` for child elements, `+` for siblings, `*` for multiplication, `{}` for text content, and `$` for sequential numbering (e.g., `nav>ul>li*3>a{Item $}`).

**Vocabulary List:**
  * **Semantic Markup:** HTML elements chosen to describe the meaning and role of their content (such as `<nav>`, `<main>`, `<aside>`) rather than their default visual styling.
  * **Landmark Element:** A structural semantic container (`<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`) exposed by assistive screen readers for rapid page navigation.
  * **`<aside>` Element:** A semantic block container for content that is tangentially or indirectly related to the main document content, commonly used for sidebars or callout boxes.
  * **`<div>` (Content Division):** A generic block-level container with no semantic meaning, used to group elements for layout or CSS styling when no semantic tag applies.
  * **`<span>` Element:** A generic inline container with no semantic meaning, used to target a small piece of inline text or content for CSS styling.
  * **HTML Entity:** A code sequence starting with `&` and ending with `;` (such as `&lt;` or `&amp;`) that tells the browser to render a reserved character or special symbol.
  * **Emmet:** A built-in VS Code feature that expands concise CSS-like shorthand expressions into full HTML structures on `Tab`.

**Key Questions:**
  * On a blog page containing a top site menu, a main blog post, and a "Related Links" sidebar, which semantic tags should wrap each of those three areas, and why does `<aside>` fit the sidebar better than `<article>`?
  * How does using `<nav>` and `<main>` instead of nested `<div>` elements help someone navigating a site with a screen reader?
  * When is it appropriate to use a `<span>` versus a `<div>`?
  * Why should you write `&lt;` and `&amp;` instead of raw `<` and `&` characters inside HTML text content?
  * What HTML structure does the Emmet abbreviation `section>h2+ul>li*2>a{Link $}` generate when you press `Tab`?