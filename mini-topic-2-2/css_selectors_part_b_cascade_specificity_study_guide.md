**Title:** CSS Selectors (Part B), Cascade & Specificity Study Guide
**Subject:** Web Development — Phase 2: Raw CSS Mastery
**Topics:**
  * Pseudo-Classes (`:hover`, `:active`, `:checked`, `:nth-of-type()`)
  * Pseudo-Elements (`::first-letter`, `::first-line`, `::selection`)
  * The CSS Cascade & Multi-Stylesheet Source Order
  * CSS Specificity Scoring & Property-Level Conflict Resolution (Review Focus)
  * Inline Styles (`style="..."`) & `!important` Overrides (Review Focus)
  * CSS Inheritance & `inherit` Keyword on Form Controls
  * Debugging Specificity & Pseudo-States in Chrome DevTools (`:hov`)

**Summary:** A focused review of CSS pseudo-selectors, cascade ordering, specificity scoring, and inheritance—reinforcing your 8/10 mastery across interactive states, `nth-of-type` formulas, DevTools debugging, and inheritance while clarifying the two concepts you missed on QuizFlex: how non-conflicting declarations from lower-specificity rules still apply alongside higher-specificity winners, and how inline `style="..."` attributes and `!important` outrank `#id` selectors.

**Key Concepts:**
  * **Property-Level Specificity Conflict Resolution (Review Focus):** CSS calculates specificity **per conflicting property**, not by discarding an entire lower-specificity rule block. If `.post button:hover` (`0-2-1`) sets `background-color: red;` and a later `button:hover` (`0-1-1`) sets `background-color: olive; font-size: 10px;`, the more specific rule wins the `background-color` conflict (`red`), while the non-conflicting `font-size: 10px;` declaration from `button:hover` **still applies** when hovering over buttons inside `.post`.
  * **Inline Styles & `!important` Hierarchy (Review Focus):** Inline `style="..."` attributes attached directly to an HTML element sit above `#id` selectors in the specificity hierarchy (`1-0-0-0` vs. `0-1-0-0`), overriding ID-based rules. Meanwhile, appending `!important` to a declaration steps outside normal specificity math altogether and forces that declaration to win automatically. Both inline styles and `!important` should be avoided in normal stylesheets because they make CSS hard to maintain and debug.
  * **Interactive & Structural Pseudo-Classes (`:pseudo-class`):** Pseudo-classes use a single colon (`:`) to target elements in a specific state or sibling position:
    * `:hover` applies while the cursor rests over an element; `:active` applies while the element is being clicked/activated (releasing the mouse button without moving off returns the element to `:hover`).
    * `:checked` targets checked checkboxes and selected radio buttons.
    * `:nth-of-type(3)` selects only the 3rd matching sibling, whereas `:nth-of-type(3n)` selects every 3rd sibling (`3rd`, `6th`, `9th`, etc.) and `:nth-of-type(2n)` selects every even sibling.
  * **Pseudo-Elements (`::pseudo-element`):** Pseudo-elements use a double colon (`::`) to style specific sub-parts of selected elements rather than interactive states—such as `::first-letter` (drop-cap initials), `::first-line` (opening line of a block), and `::selection` (highlighted text colors).
  * **The CSS Cascade & `<link>` Order:** When two rules have **identical specificity** (such as `h1, h2 { color: yellow; }` in `app.css` and `h1, h2 { color: olivedrab; }` in `more_styles.css`), source order decides the winner—the rule declared last (or in the stylesheet linked lower in `<head>`) overrides earlier ones.
  * **Specificity Scoring (`ID` – `Class/Attr/Pseudo-Class` – `Element/Pseudo-Element`):** Specificity compares three independent columns from left to right:
    1. **IDs (`1-0-0`):** One `#id` selector (`#signup`, `1-0-0`) outweighs any combination of classes and elements (`button:hover`, `0-1-1`).
    2. **Classes, Attributes & Pseudo-Classes (`0-1-0`):** A single `.highlight` class (`0-1-0`) outweighs any number of chained element selectors (even 11 elements `0-0-11`), because columns do not carry over like base-10 numbers.
    3. **Elements & Pseudo-Elements (`0-0-1`):** Used to break ties only when the ID and class columns are equal.
  * **CSS Inheritance & Form Controls:** Inheritable properties (such as `color` and `font-family`) cascade down from ancestors (`body`, `section`, `form`) to descendants unless overridden. However, form inputs (`<input>`) and `<button>` elements do **not** inherit `color` by default—to force them to adopt their parent's text color, explicitly set `color: inherit;` on `input` and `button`.
  * **Chrome DevTools Styles & `:hov` Panel:** In Chrome DevTools **Elements → Styles**, crossed-out declarations show rules that lost a specificity or cascade battle, and the **`:hov` (Toggle Element State)** checkbox lets you lock `:hover` or `:active` states on an element while inspecting its styles.

**Vocabulary List:**
  * **Pseudo-Class (`:`):** A selector modifier targeting a dynamic state or structural sibling position of an element (e.g., `:hover`, `:active`, `:checked`, `:nth-of-type()`).
  * **Pseudo-Element (`::`):** A selector modifier targeting a specific sub-portion of an element's rendered content (e.g., `::first-letter`, `::first-line`, `::selection`).
  * **The Cascade:** The top-to-bottom evaluation order in CSS where later declarations of equal specificity overwrite earlier ones across rules and linked stylesheets.
  * **Specificity:** The weight calculation (`IDs` > `Classes/Attributes/Pseudo-Classes` > `Elements/Pseudo-Elements`) browsers use to resolve conflicting property declarations on the same element.
  * **Inline Style:** A `style="..."` attribute written directly inside an HTML opening tag that outranks `#id`, `.class`, and element selectors.
  * **`!important`:** A declaration flag placed before the semicolon (`color: magenta !important;`) that bypasses normal specificity rules to force an override.
  * **CSS Inheritance:** The automatic passing of certain property values (like `color` and `font-family`) from parent elements down to child elements.
  * **`inherit` Keyword:** A CSS property value forcing an element (such as `<input>` or `<button>`) to adopt the computed value of that property from its nearest parent.

**Key Questions:**
  * If `.card a:hover` sets `color: navy;` and a later rule `a:hover` sets `color: crimson; text-decoration: underline;`, what color and underline styling appear when hovering over a link inside `.card`, and why?
  * Why does `#submit-btn { background-color: #0f172a; }` prevent `button:hover { background-color: #16a34a; }` from changing the button's background color on hover, and what happens if you add `style="background-color: coral;"` inline on that same button?
  * How many elements are styled by `.item:nth-of-type(4)` compared to `.item:nth-of-type(4n)` in a list of 12 sibling `.item` cards?
  * If `base.css` is linked before `theme.css` in `<head>` and both define `h2 { color: ...; }`, which file wins, and what happens when you swap their `<link>` tag order?
  * Why does `<button>` text stay black when you set `form { color: teal; }`, and which CSS declaration makes `<button>` adopt `teal` from `<form>`?