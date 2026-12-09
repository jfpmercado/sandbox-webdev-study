**Title:** CSS Colors & Typography Study Guide
**Subject:** Web Development — Phase 2: Raw CSS Mastery
**Topics:**
  * Additive RGB Color Model (`rgb()`)
  * Hexadecimal Color Notation & 3-Digit Shorthand
  * CSS Semicolon Termination Rules
  * Text Alignment, Font Weight & Text Decoration
  * Unitless `line-height` Multiplier & Pixel Sizing (`px`) (Review Focus)
  * `font-family` Priority Stacks & Generic Fallbacks (Review Focus)
**Summary:** A focused review of CSS color systems and typography properties—reinforcing your strong 8/10 grasp of RGB/hexadecimal color encoding, CSS declaration syntax, and text styling while clarifying the two concepts you missed on QuizFlex: calculating line box height with a unitless `line-height` multiplier and resolving left-to-right priority order in a `font-family` stack.
**Key Concepts:**
  * **Unitless `line-height` Multiplier (Review Focus):** When you pass a plain number to `line-height` (such as `line-height: 2.5;`), the browser **multiplies** the element's `font-size` by that number rather than adding to it. For example, an element with `font-size: 20px;` and `line-height: 2.5;` produces a line box height of $20\text{px} \times 2.5 = 50\text{px}$ (not $22.5\text{px}$).
  * **`font-family` Stack Priority & Fallbacks (Review Focus):** A `font-family` declaration lists preferred fonts in strict left-to-right priority order, ending with a generic family fallback (`serif`, `sans-serif`, `monospace`, `fantasy`). The browser checks each font from left to right and renders the **first** font installed on the user's system—for instance, in `font-family: "Segoe UI", Futura, Arial, sans-serif;`, a Mac missing `Segoe UI` stops at `Futura` and renders it rather than skipping ahead to `Arial` or `sans-serif`.
  * **Additive RGB Color System (`rgb()`):** Screens mix red, green, and blue light channels, each ranging from `0` (off) to `255` (full intensity). Maxing out red and green with zero blue (`rgb(255, 255, 0)`) produces pure yellow, `rgb(255, 255, 255)` produces white, and `rgb(0, 0, 0)` produces black.
  * **Hexadecimal Colors & 3-Digit Shorthand:** Hex codes (`#RRGGBB`) represent the same `0`–`255` RGB channels in base-16 notation (`0`–`9` and `A`–`F`, where `F` equals decimal `15` and `FF` equals `255`). When all three pairs consist of identical digits, you can compress the code to 3 digits—so `#c5e` expands to `#cc55ee`.
  * **Semicolon Termination in CSS Rules:** Every `property: value;` declaration inside a CSS rule must end with a semicolon (`;`). Omitting a semicolon causes the browser to silently ignore the malformed declarations without throwing a visible error.
  * **Text Alignment (`text-align`):** `text-align` controls the horizontal alignment of text **inside** the element's own content box rather than moving the element itself on the page (so `width: 50%; text-align: right;` aligns text flush against the right edge of that 50%-wide box).
  * **Font Weight & Text Decoration:** `font-weight` adjusts text thickness using keywords (`normal`, `bold`) or numeric steps (`100`–`900`, where `400` is normal and `700` is bold); if a requested weight like `900` is unavailable in the active font, the browser falls back to the closest available weight (`700`). Meanwhile, `text-decoration: none;` cleanly removes the default underline from `<a>` hyperlinks.
  * **Pixel Sizing (`px`) as an Absolute Unit:** Setting `font-size` in `px` locks text to a fixed size that does not scale relative to any parent element's `font-size` (unlike relative units such as `em` or `rem`).
**Vocabulary List:**
  * **RGB Color Model:** An additive color system in CSS (`rgb(r, g, b)`) that combines red, green, and blue light channels from `0` to `255`.
  * **Hexadecimal Color:** A base-16 color code prefixed with `#` (`#RRGGBB`) using digits `0`–`9` and letters `A`–`F` (where `F` = $15$).
  * **Three-Digit Hex Shorthand:** A compact `#RGB` hex code valid when each color channel pair uses identical digits (e.g., `#c5e` equals `#cc55ee`).
  * **Unitless `line-height`:** A numeric multiplier on `line-height` (such as `2.5`) that scales each line box height proportionally by multiplying against the element's `font-size`.
  * **Font Stack:** A comma-separated list of font names in `font-family` evaluated from left to right until the browser finds an installed font.
  * **Generic Font Family:** A broad fallback typography category (`serif`, `sans-serif`, `monospace`, `fantasy`) placed at the end of a font stack so the browser can select a default system font if none of the named fonts exist.
  * **Absolute Unit (`px`):** A fixed CSS length unit whose rendered size remains independent of parent or root element sizing.
  * **`text-decoration`:** A CSS property controlling decorative lines on text (`underline`, `overline`, `line-through`, or `none`).
**Key Questions:**
  * If a `<p>` element has `font-size: 16px;` and `line-height: 2;`, what is the exact pixel height of each line box, and why?
  * Given `font-family: "Helvetica Neue", Verdana, Arial, sans-serif;`, which font renders on a machine that lacks `Helvetica Neue` but has both `Verdana` and `Arial` installed?
  * How do you expand the 3-digit hex shorthand `#3a9` into its full 6-digit hexadecimal representation, and what decimal value does the digit `A` represent?
  * What happens in Chrome if you forget the semicolon at the end of the first declaration inside `h1 { color: teal font-size: 40px; }`?
  * If an `<h2>` has `width: 60%;` and `text-align: center;`, is the `<h2>` box centered on the webpage, or is the text centered within the 60%-wide `<h2>` box?