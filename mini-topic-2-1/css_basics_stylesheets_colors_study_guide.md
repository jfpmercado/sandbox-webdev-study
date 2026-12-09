**Title:** CSS Basics, Stylesheets & Colors Study Guide
**Subject:** Web Development — Phase 2: Raw CSS Mastery
**Topics:**
  * Separation of Concerns: HTML Content vs. CSS Presentation (Review Focus)
  * CSS Rule Syntax (`selector { property: value; }`) and Element Selectors
  * Connecting External Stylesheets (`<link>`) vs. Internal and Inline Styles
  * `color` vs. `background-color` and Block-Level Element Width (Review Focus)
  * `background-color` vs. the `background` Shorthand Property
  * Developer Workflow: Navigating the MDN CSS Reference

**Summary:** A focused review of CSS fundamentals, stylesheet inclusion methods, and color properties—reinforcing your 8/10 mastery of CSS rule anatomy, external `<link>` wiring, and text vs. background colors while clarifying the two concepts you missed on QuizFlex: how HTML preserves all underlying content and default element semantics when CSS is removed, and how `background-color` stretches across the full horizontal width of block-level elements.

**Key Concepts:**
  * HTML Content Persistence Without CSS (Review Focus): HTML defines the semantic content (nouns) of a page, while CSS controls its visual appearance (adjectives). If all rules in a `.css` file are deleted, all text, headings, and images remain visible using the browser's default styles—headings stay headings rather than converting into plain `<p>` tags, simply losing custom fonts, colors, and layout.
  * Block-Level Elements and `background-color` Width (Review Focus): Because block-level elements such as `<h1>`–`<h6>` and `<p>` occupy the full horizontal width of their parent container by default, applying `background-color` (e.g., `h2 { background-color: plum; }`) highlights the entire horizontal block across the screen rather than wrapping tightly around just the text characters.
  * CSS Rule Anatomy: Every CSS rule follows the template `selector { property: value; }`, targeting HTML elements (such as `h1`, `p`, `a`, or `button`) and applying one or more semicolon-terminated declarations inside curly braces.
  * External Stylesheets vs. `<style>` and Inline Styles: Writing CSS in a standalone `.css` file and linking it across pages is best practice because styles can be shared and updated from a single location. Inline `style="..."` attributes require repetitive duplication, and `<style>` tags inside `<head>` only apply to a single HTML document.
  * Linking External Stylesheets (`<link>`): Connect an external `.css` file by placing `<link rel="stylesheet" href="path/to/styles.css">` inside the HTML document's `<head>`, ensuring the relative `href` path matches the stylesheet's folder location.
  * `color` vs. `background-color` vs. `background`: The `color` property sets the foreground text color of an element, `background-color` sets a solid background color behind the element, and `background` is a broader shorthand property capable of setting background images, gradients, and positioning in addition to solid colors.
  * Look-Up Workflow with MDN CSS Reference: Because CSS contains hundreds of specialized properties (such as `conic-gradient` or individual border properties), developers rely on the MDN CSS Reference and documentation examples rather than memorizing every property upfront.

**Vocabulary List:**
  * CSS (Cascading Style Sheets): A stylesheet language used to describe the visual presentation, colors, typography, and layout of HTML documents.
  * CSS Rule: A complete styling block consisting of a selector followed by curly braces containing one or more `property: value;` declarations.
  * Selector: The part of a CSS rule before the opening `{` that identifies which HTML elements on the page will receive the styles (e.g., `h1`, `a`, `button`).
  * External Stylesheet: A separate `.css` file linked to one or more HTML documents via a `<link>` element in `<head>` for centralized, reusable styling.
  * `<link>` Element: A void HTML metadata tag placed inside `<head>` with `rel="stylesheet"` and `href="..."` to load an external CSS file.
  * `color` Property: The CSS property that controls the foreground text color of selected elements.
  * `background-color` Property: The CSS property that fills an element's background box with a solid color.
  * `background` Shorthand: A multi-purpose CSS property that can configure solid colors, background images, gradients, and repeat/position rules in one declaration.

**Key Questions:**
  * If you delete every rule from your linked `app.css` file while leaving `index.html` intact, what happens to your headings, paragraphs, and images when you reload Chrome?
  * Why does `h2 { background-color: plum; }` create a full-width colored bar across the page even when the `<h2>` contains only a short four-letter word?
  * Why are external `.css` stylesheets preferred over inline `style` attributes and `<style>` tags on multi-page websites?
  * What HTML tag, attributes, and placement are required to connect `styles/app.css` to `index.html`?
  * What is the difference between setting `color: magenta;` and `background-color: cyan;` on a `<button>` element?