# Coding Exercise 2.3: Zero-Trust Node Grid & Scalable Component System (Spec-Only)

## Rules of Engagement (Phase 2 Mode)

* **Zero Starter Code:** Author 100% of your HTML5 and CSS3 files yourself from scratch—no pre-written tags or templates.
* **No Inline Styles or `!important`:** Do **not** use `style="..."` attributes, `<style>` tags, or `!important` anywhere in your files.
* **WCAG AA Contrast Habit:** Verify that every foreground/background color pairing across light and dark surfaces meets the $4.5:1$ WCAG AA contrast minimum in Chrome DevTools.

---

## Step 1: Workspace & Cross-Site Navigation Setup

1. Inside your `sandbox-webdev-study` repository, create a new folder named `mini-topic-2-3`.
2. Inside `mini-topic-2-3`, create:
   * An HTML file named `telemetry-cards.html`
   * A `styles/` subfolder containing an external stylesheet named `box-layout.css`
3. Update your root `roadmap.html` `<nav>` list to include a relative link to `mini-topic-2-3/telemetry-cards.html`.

---

## Step 2: HTML5 Document Specification (`telemetry-cards.html`)

Build a **Zero-Trust Network Telemetry & Component Grid** page using clean, semantic HTML5:

1. **Document Head (`<head>`):**
   * Complete HTML5 boilerplate (`<!DOCTYPE html>`, `<html lang="en">`, UTF-8 charset, responsive viewport meta tag, and `<title>Zero-Trust Node Telemetry &amp; Component Grid</title>`).
   * Connect `styles/box-layout.css` using a `<link>` element.

2. **Top Banner & Horizontal Navigation (`<header>`):**
   * Add one `<h1>` (`Zero-Trust Network Telemetry Grid`) followed by a `<p>` subtitle (`Edge Firewall, WAF & API Cluster Health`).
   * Add a `<nav>` containing an unordered list (`<ul>` with `<li>` links) connecting to `../roadmap.html`, `../mini-topic-2-2/soc-triage.html`, `../mini-topic-2-1/status-board.html`, and an in-page jump `#unit-lab`.

3. **Main Content (`<main>`):**
   * **Section 1 — Box-Sizing Comparison Deck (`<section class="deck">`):**
     * Add an `<h2>` heading (`Gateway Node Cards: content-box vs. border-box`).
     * Create **3 sibling `<article class="node-card">` cards** representing edge infrastructure nodes (for example: `Manila Edge WAF`, `Singapore API Gateway`, and `Tokyo Auth Cluster`).
     * Give **only the first card** an additional class `legacy-box` (`class="node-card legacy-box"`), leaving the other two as `class="node-card"` so you can visually compare default `content-box` against `box-sizing: border-box` side by side.
     * Inside **each** card, include in order:
       1. A circular badge `<div class="node-avatar">` containing 3-letter airport/region initials (`MNL`, `SGP`, `TYO`).
       2. An `<h3>` node title.
       3. A `<p>` telemetry summary containing an inline `<span class="inline-tag">` protocol pill (such as `TLS 1.3` or `mTLS`).
       4. A reusable action `<button class="btn" type="button">Inspect Node</button>`.
     * At the bottom of Section 1, add a `<div class="maintenance-banner hidden-alert">` containing a `<p>` notice (`Scheduled Kernel Patch Window: Sunday 02:00 UTC`) so you can verify `display: none;` behavior in DevTools.

   * **Section 2 — Relative Units & Nested Hierarchy Lab (`<section id="unit-lab" class="unit-lab">`):**
     * Add an `<h2>` heading (`Scalable Typography & Component Sizing Lab`).
     * **Part A — `rem` + `em` Button Scale (`<div class="button-showcase">`):**
       * Add an `<h3>` (`Proportional Component Scaling`) and **3 `<button>` elements**:
         * `<button class="btn" type="button">Standard Action (1rem)</button>`
         * `<button class="btn btn-large" type="button">Primary Escalation (1.35rem)</button>`
         * `<button class="btn btn-compact" type="button">Quick Ping (0.85rem)</button>`
     * **Part B — `em` Compounding vs. `rem` Stability (`<div class="nest-comparison">`):**
       * Create two side-by-side panels: `<div class="list-panel em-nest">` (`<h3>em Nesting (Compounds)</h3>`) and `<div class="list-panel rem-nest">` (`<h3>rem Nesting (Stable)</h3>`).
       * Inside **each** panel, build a **3-level nested `<ul>`** (outer `<ul>` $\rightarrow$ `<li>` $\rightarrow$ nested `<ul>` $\rightarrow$ `<li>` $\rightarrow$ inner `<ul>` $\rightarrow$ `<li>` representing `APAC Region` $\rightarrow$ `Manila Zone` $\rightarrow$ `Pod ingress-01`). Remember to nest each sub-`<ul>` *inside* its parent `<li>` before `</li>`!

4. **Footer (`<footer>`):**
   * Add a `<footer>` containing a `<p>` copyright notice with `&copy;`.

---

## Step 3: CSS Layout, Box Model & Relative Units Specification (`styles/box-layout.css`)

Write clean, well-organized CSS rules in `styles/box-layout.css` following these specifications:

1. **Root Font Scale, Reset & Global `border-box` (`html`, `body`, `*, *::before, *::after`):**
   * Set `html` `font-size` to `16px` (`1rem = 16px` anchor).
   * Reset the browser's default `$8\text{px}$` margin on `body` using `margin: 0;`, and set `background-color: #f1f5f9;`, `color: #0f172a;`, and a clean sans-serif `font-family`.
   * Apply `box-sizing: border-box;` across all elements using `*, *::before, *::after` so declared widths and heights include padding and borders by default.

2. **Top Banner & Percentage `line-height` Precision (`header`, `header h1`, `header nav ul`, `header nav li`, `header a` — QuizFlex Review Target):**
   * Style `header` with `background-color: #0f172a;`, `color: #f8fafc;`, `padding: 24px 32px;`, and set an explicit parent `line-height: 100px;` on `header`.
   * Style `header h1` with `margin: 0;`, `font-size: 40px;`, and `line-height: 150%;`. *(Observe that percentage `line-height` calculates relative to `h1`'s own `font-size`—$40\text{px} \times 1.50 = 60\text{px}$—ignoring `header`'s `100px` line-height!)*
   * Style `header p` with `margin: 8px 0 0 0;`, `line-height: 1.5;`, and `color: #cbd5e1;`.
   * Remove list bullets and default padding on `header nav ul` (`list-style: none; padding: 0; margin: 16px 0 0 0;`) and arrange `header nav li` horizontally in a single row using `display: inline-block;` with `margin-right: 16px;`.
   * Style `header a` with `color: #7dd3fc; text-decoration: none; font-weight: 700;`.

3. **Inline-Block Node Cards & Box-Sizing Overflow Comparison (`.deck`, `.node-card`, `.legacy-box` — QuizFlex Review Target):**
   * Center `.deck` on the page with `width: 90%; max-width: 1100px; margin: 32px auto;`.
   * Style `.node-card` with `display: inline-block;`, `vertical-align: top;`, `width: 280px;`, `padding: 20px;`, `border: 4px solid #1e293b;`, `border-left-style: dashed;` (combining `border` shorthand with an individual side override!), `border-radius: 12px;`, `margin: 12px;`, and `background-color: #ffffff;`.
   * Override **only** `.legacy-box` with `box-sizing: content-box;` and `border-color: #b91c1c;`. *(Notice how `.legacy-box` renders wider than its two `border-box` neighbors because its `$20\text{px}$` horizontal padding and `$4\text{px}$` borders add on top of `$280\text{px}$` to reach `$328\text{px}$` outer width, whereas the `border-box` cards stay locked at `$280\text{px}$` outer width with `$232\text{px}$` inner content!)*

4. **Circular Avatar, Inline Tag & `display: none` (`.node-avatar`, `.inline-tag`, `.hidden-alert`):**
   * Style `.node-avatar` with `width: 64px; height: 64px;`, `border-radius: 50%;` (curving all four corners into a circle), `background-color: #0f172a; color: #38bdf8;`, `text-align: center; line-height: 64px; font-weight: 700;`, and `margin: 0 auto 16px auto;`.
   * Style `.inline-tag` with `background-color: #fef3c7; color: #78350f;`, `padding: 2px 8px 2px 8px;` (4-value clockwise shorthand), `margin: 0 4px;`, and `border-radius: 4px; font-weight: 700;`.
   * Style `.hidden-alert` with `display: none;`.

5. **Scalable `rem` + `em` Button Component System (`.btn`, `.btn-large`, `.btn-compact` — QuizFlex Review Target):**
   * Style `.btn` with `font-size: 1rem;`, `padding: 0.6em 1.25em;`, `border-radius: 0.45em;`, `border: 2px solid #0369a1;`, `background-color: #0284c7; color: #ffffff; font-weight: 700; cursor: pointer;`.
   * Add `.btn:hover` with `background-color: #0369a1;`.
   * Create size modifiers by changing **only** `font-size` in `rem`:
     * `.btn-large`: `font-size: 1.35rem;`
     * `.btn-compact`: `font-size: 0.85rem;`
   * *(Because `padding` and `border-radius` are defined in `em`, each button's internal padding and corner radius scale automatically in proportion to its own text size!)*

6. **Nested Lists: `em` Compounding vs. `rem` Stability (`.unit-lab`, `.button-showcase`, `.list-panel`, `.em-nest ul`, `.rem-nest ul`):**
   * Style `.unit-lab` with `width: 90%; max-width: 1100px; margin: 32px auto; padding: 24px; background-color: #ffffff; border: 2px solid #cbd5e1; border-radius: 12px;`.
   * Add `margin-bottom: 24px;` to `.button-showcase`.
   * Style `.list-panel` with `display: inline-block; vertical-align: top; width: 45%; padding: 16px; margin: 8px; border: 2px solid #94a3b8; border-radius: 8px;`.
   * Set `.em-nest ul { font-size: 1.25em; }` to observe exponential font-size compounding across the 3 nested levels (`20px` $\rightarrow$ `25px` $\rightarrow$ `31.25px`).
   * Set `.rem-nest ul { font-size: 1.25rem; }` to verify all 3 nested levels stay anchored at `20px` (`16px * 1.25`).

7. **Footer (`footer`):**
   * Style `footer` with `background-color: #0f172a; color: #cbd5e1; padding: 20px 32px; text-align: center; margin-top: 40px;`.

---

## Step 4: Chrome DevTools Box Model & Computed Units Audit (Four Mandatory Checks)

Open `mini-topic-2-3/telemetry-cards.html` in Chrome via **Live Server** and run these four inspections:

1. **`content-box` vs. `border-box` Box Model Check (QuizFlex Review Target):**
   * Right-click the first card (`.legacy-box`) $\rightarrow$ **Inspect** $\rightarrow$ look at the Box Model diagram in **Computed** and confirm its inner content is `280px` while its total outer border-to-border width is `328px`. Then inspect the second card (`.node-card`) and confirm its inner content shrank to `232px` so its total outer width stays locked at `280px`.
2. **Computed Percentage `line-height` Check (QuizFlex Review Target):**
   * Inspect `header h1` $\rightarrow$ **Computed** tab $\rightarrow$ confirm `line-height` resolved to **`60px`** ($40\text{px} \times 150\%$).
3. **`rem` + `em` Button & Root Scale Experiment (QuizFlex Review Target):**
   * Compare the computed `padding` and `border-radius` of `.btn` (`16px` text) vs. `.btn-large` (`21.6px` text) in the **Computed** tab.
   * Then click `<html>` in DevTools **Styles**, temporarily change `font-size: 16px;` to `font-size: 20px;`, and watch your `rem` headings, `rem` buttons, and `em` button padding scale together smoothly—then restore `16px`.
4. **Nested `em` vs. `rem` & `display: none` Audit:**
   * Inspect the deepest `<li>` inside `.em-nest` (`31.25px`) vs. `.rem-nest` (`20px`), and verify `.hidden-alert` is still visible in the DevTools **Elements** tree while occupying `0 x 0` space on screen.
   * Run **Format Document** (`Shift + Alt + F` / `Shift + Option + F`) in VS Code and push your work to GitHub.

## How to Submit

Paste your `telemetry-cards.html`, `styles/box-layout.css`, and updated `roadmap.html` code (along with a quick note of your Chrome DevTools Box Model and Computed unit checks) into the chat for review!