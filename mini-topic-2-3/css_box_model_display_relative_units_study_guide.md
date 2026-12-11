**Title:** CSS Box Model, Display & Relative Units Study Guide
**Subject:** Web Development — Phase 2: Raw CSS Mastery
**Topics:**

* The Four Layers of the CSS Box Model (`content`, `padding`, `border`, `margin`)
* `content-box` vs. `box-sizing: border-box` Outer Dimension Math (Review Focus)
* Borders, Shorthand Overrides, and `border-radius` (`px` vs. `%`)
* Padding vs. Margin, Clockwise Shorthand, and Browser Default `<body>` Margin
* The `display` Property (`block`, `inline`, `inline-block`, `none`)
* Relative Units: Percentages (`%`), `em`, and `rem` (Review Focus)
* Pairing `rem` Typography with `em` Component Spacing (Review Focus)

**Summary:** A comprehensive reference guide consolidating your 17/20 performance on the **CSS Box Model, Display & Units QuizFlex**—reinforcing your strong grasp of box model layers, border/padding/margin shorthands, `display` layout modes, and `em`/`rem` nesting behavior while clarifying the three concepts missed on QuizFlex: calculating outer vs. inner dimensions under `content-box` and `box-sizing: border-box`, resolving percentage `line-height` relative to an element's own `font-size`, and combining `rem` text sizing with `em` proportional spacing.

**Key Concepts:**

* **The Four Box Model Layers (Inside Out):** Every HTML element is treated by the browser as a rectangular box made of four concentric layers from innermost to outermost: **Content** (text/media area), **Padding** (inner space between content and border), **Border** (the edge frame), and **Margin** (outer transparent space separating the element from neighbors).
* **`content-box` vs. `box-sizing: border-box` Math (Review Focus):**
  * **Default (`box-sizing: content-box`):** `width` and `height` size **only** the inner content area; left/right `padding` and `border` are **added on top**. For example, `width: 200px; padding: 15px; border: 5px solid black;` renders at $200 + 15 + 15 + 5 + 5 = 240\text{px}$ wide from outer border edge to outer border edge.
  * **`box-sizing: border-box`:** Locks the **total outer border-to-border width** at the declared `width` ($200\text{px}$), automatically subtracting left/right padding and border from the inner content area ($200 - 30 - 10 = 160\text{px}$ inner content width).
* **Borders & `border-radius`:** A border requires `border-style` (such as `solid` or `dashed`) to become visible; the `border` shorthand sets width, style, and color in one line (`border: 4px solid black;`) and can be customized on individual sides afterward (`border-left-style: dotted;`). On a square element, `border-radius: 10px;` creates subtle rounded corners, while `border-radius: 50%;` curves all four corners into a full circle.
* **Padding, Margin & Browser Default Spacing:** `padding` sits inside the border and displays the element's `background-color`, whereas `margin` sits outside the border and remains transparent. Four-value shorthands (`padding: 10px 20px 30px 40px;`) apply clockwise in **Top, Right, Bottom, Left** order. Remember that browsers apply a default `$8\text{px}$` `margin` to `<body>`—reset it with `body { margin: 0; }` to remove edge gaps.
* **`display` Modes (`block`, `inline`, `inline-block`, `none`):**
  * `block`: Claims a full horizontal line, forces line breaks, and respects `width`, `height`, `padding`, and `margin` on all four sides.
  * `inline`: Flows horizontally beside neighboring text; **ignores** `width`, `height`, and vertical `margin` (while horizontal `margin` pushes inline neighbors and vertical `padding` overlaps adjacent lines without pushing them).
  * `inline-block`: Sits inline side-by-side with neighbors **while** respecting explicit `width`, `height`, and all four sides of `margin` and `padding`.
  * `none`: Hides the element completely and collapses its layout space to zero while keeping it present in the DOM.
* **Percentage Units (`%`) Across Properties (Review Focus):** On `width` and `height`, percentages scale relative to the **parent container's** dimensions (e.g., `width: 50%;` inside a `$600\text{px}$` parent computes to `$300\text{px}$`). However, on `line-height`, a percentage scales relative to the **element's own `font-size`**—so an `<h1>` with `font-size: 40px; line-height: 150%;` computes to $40\text{px} \times 1.50 = 60\text{px}$ (regardless of any parent `line-height`).
* **`em` vs. `rem` & Component Scaling Strategy (Review Focus):**
  * **`em`:** Relative to the **parent's `font-size`** when used on `font-size` itself (which can snowball across deeply nested lists), and relative to the **element's own computed `font-size`** when used on `padding`, `margin`, or `border-radius`.
  * **`rem` (Root `em`):** Always relative to the root `<html>` element's `font-size` (`1rem` = root `font-size`), preventing nested snowballing while still scaling globally whenever `html { font-size: ...; }` changes.
  * **Best-Practice Pairing (`rem` + `em`):** Developers commonly set a component's `font-size` in `rem` (so text scales cleanly with the global root document scale) while setting `padding` and `border-radius` in `em` (so internal padding and corner rounding scale proportionally to that component's own text size).

**Vocabulary List:**

* **CSS Box Model:** The layout model treating every HTML element as four nested boxes: content, padding, border, and margin.
* **`box-sizing: border-box`:** A CSS mode where declared `width` and `height` include content, padding, and border rather than adding padding and border outside the declared dimensions.
* **`padding`:** Transparent inner spacing between an element's content box and its border that inherits the element's `background-color`.
* **`margin`:** Transparent outer spacing outside an element's border that separates it from neighboring elements.
* **`display: inline-block`:** A display mode that keeps elements flowing horizontally on the same line while honoring `width`, `height`, and vertical `margin`.
* **`display: none`:** A display value that removes an element from visual rendering and layout flow without deleting it from the HTML DOM.
* **`em` Unit:** A relative CSS unit equal to the parent's `font-size` when sizing text, or the element's own `font-size` when sizing spacing and radii.
* **`rem` Unit:** A relative CSS unit always anchored to the `font-size` of the root `<html>` element regardless of nesting depth.

**Key Questions:**

* A card `<div>` has `width: 240px; padding: 20px; border: 5px solid black;`. What is its outer border-to-border width under default `content-box`, and what happens to its outer width and inner content width when you add `box-sizing: border-box;`?
* Why does an `<h1>` with `font-size: 32px; line-height: 150%;` inside a `<section style="line-height: 90px;">` compute to a `line-height` of `$48\text{px}$` rather than `$90\text{px}$` or `$150\text{px}$`?
* Why do three `200px` by `200px` `<div>` cards lose their width, height, and vertical margins when given `display: inline;`, and how does `display: inline-block;` fix them?
* How does `rem` prevent text size compounding in deeply nested `<ul>` lists compared to `em`?
* Why is setting `font-size` in `rem` and `padding`/`border-radius` in `em` on a `<button>` superior to hardcoding all three in `px`?