**Title:** CSS Selectors (Part A): Core & Combinator Selectors Study Guide
**Subject:** Web Development — Phase 2: Raw CSS Mastery
**Topics:**

* Universal Selector (`*`), Element Selectors, and Selector Lists (`,`)
* Unique ID Selectors (`#id`) vs. Reusable Class Selectors (`.class`)
* Compound Selectors (`element.class`)
* DOM Combinators: Descendant (` `), Direct-Child (`>`), and Adjacent Sibling (`+`)
* Attribute Selectors (`[attr="val"]`, `*=`, `$=`) and Case Sensitivity

**Summary:** A complete reference guide capturing every selector and combinator pattern from your 10/10 **CSS Selectors (Part A) QuizFlex**—covering how to style element groups with selector lists, isolate unique elements with `#id`, create reusable cross-tag styles with `.class`, navigate parent-child and sibling relationships with combinators, and target specific HTML attributes without adding extra markup.

**Key Concepts:**

* **Universal Selector (`*`) Trade-offs:** The `*` selector matches every single element in the DOM—including empty `<div>` containers, `<input>` fields, `<button>` controls, and `<img>` elements—making it overly broad and inefficient for applying text or background styles across large documents.
* **Selector Lists (`,`) vs. Descendant Spaces (` `):** Separating selectors with a comma (such as `h1, h2 { color: darkslateblue; }`) applies the same declarations to **all** listed elements independently across the page, whereas omitting the comma (`h1 h2`) looks for `<h2>` elements nested inside an `<h1>`.
* **ID Selectors (`#id`) for Single Elements:** Adding an `id` attribute (e.g., `id="signup"`) creates a unique hook targeted in CSS with `#signup`. Because an `id` is a unique identifier (also used for `<label for="...">` pairing), each `id` value should appear on **only one** element per HTML page.
* **Class Selectors (`.class`) for Reusable Groups:** Adding a `class` attribute (e.g., `class="tag"`) creates a reusable styling group targeted with `.tag`. Classes can be applied to multiple elements on the same page and work across **different** HTML tag types (for example, applying `.tag` to both `<span>` badges and `<a>` links).
* **Compound Selectors (`section.post` vs. `section .post`):** Chaining an element selector and a class selector **without a space** (`section.post`) matches only `<section>` elements that also carry `class="post"` (excluding `<aside class="post">`). Adding a space (`section .post`) changes the meaning to a descendant selector matching elements with `.post` *inside* a `<section>`.
* **Descendant Combinator (`ancestor descendant`):** A space between two selectors (such as `footer a`) matches any `<a>` element nested at **any depth** inside `<footer>` (whether 1 level deep or 4 levels deep inside `<nav><ul><li>`).
* **Direct-Child Combinator (`parent > child`):** The greater-than symbol (`>`) narrows selection to elements that are **direct children** exactly one level below the parent—so `footer > a` matches `<a href="/license">` placed immediately inside `<footer>`, while skipping links nested deeper inside `<nav><ul><li>`.
* **Adjacent Sibling Combinator (`prev + next`):** The plus sign (`+`) selects an element that comes **immediately after** the first element on the exact same nesting level (sharing the same parent). For example, `h2 + button` styles only the first `<button>` immediately following an `<h2>`, skipping any second `<button>` after it.
* **Attribute Selectors (`[attr="val"]` & Substring Matching):** Square brackets select elements based on their HTML attributes—most commonly form control types like `input[type="password"]`. Fuzzy substring variants include `*=` (contains substring anywhere, e.g., `a[href*="google"]`) and `$=` (ends with suffix, e.g., `a[href$=".org"]`). By default, attribute value matching is **case-sensitive** (`"google"` matches `google.com` but not `Google.com`).

**Vocabulary List:**

* **Universal Selector (`*`):** A wildcard selector that matches every element node in the HTML document.
* **Selector List (`,`):** Two or more selectors separated by commas that share the same CSS declaration block.
* **ID Selector (`#name`):** A CSS selector targeting the single element whose `id` attribute matches `name`.
* **Class Selector (`.name`):** A CSS selector targeting all elements whose `class` attribute includes `name`.
* **Compound Selector:** Two or more simple selectors written together with no space (such as `section.post`) requiring a single element to satisfy all conditions simultaneously.
* **Combinator:** A punctuation character or space (` `, `>`, `+`) placed between selectors to define a structural relationship in the DOM tree.
* **Descendant Combinator (` `):** A space combinator selecting elements nested anywhere inside a specified ancestor element.
* **Direct-Child Combinator (`>`):** A combinator selecting only elements whose immediate parent matches the left-hand selector.
* **Adjacent Sibling Combinator (`+`):** A combinator selecting only the element immediately following a specified sibling at the same DOM level.
* **Attribute Selector (`[attr="value"]`):** A selector matching elements based on the presence or value of an HTML attribute.

**Key Questions:**

* Why does `h1, h2 { color: purple; }` style both `<h1>` and `<h2>` headings across a page, whereas `h1 h2 { color: purple; }` styles neither unless an `<h2>` is nested inside an `<h1>`?
* Inside `<footer><nav><ul><li><a href="/terms">Terms</a></li></ul></nav><a href="/license">License</a></footer>`, which link(s) match `footer a` versus `footer > a`?
* What is the difference between `section.post` (no space) and `section .post` (with a space) when styling `<section class="post">` and `<aside class="post">`?
* In `<article><h2>Update</h2><button>Like</button><button>Share</button></article>`, which button(s) match `h2 + button`, and why?
* Why does `a[href*="google"]` match `https://www.google.com` while skipping `https://www.Google.com` by default?