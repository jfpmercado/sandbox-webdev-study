# Coding Exercise 2.2: SOC Threat Feed & Firewall Triage Console (Spec-Only)

## Rules of Engagement (Phase 2 Mode)
* **Zero Starter Code:** Write 100% of your HTML5 and CSS3 files from scratch—no pre-written tags or templates.
* **No Inline Styles or `!important`:** Do **not** use `style="..."` attributes, `<style>` tags, or `!important` anywhere in your code. Solve every styling conflict using clean selector specificity and stylesheet order.
* **WCAG AA Contrast Habit:** Every text/background pairing across light and dark surfaces must pass the **$4.5:1$** WCAG AA contrast check in Chrome DevTools.

---

## Step 1: Workspace & Multi-Stylesheet Setup
1. Inside your `sandbox-webdev-study` repository, create a new subfolder named `mini-topic-2-2`.
2. Inside `mini-topic-2-2`, create:
   * An HTML file named `soc-triage.html`
   * A `styles/` subfolder containing **two** external stylesheets:
     * `styles/base.css` (global theme, inheritance, layout landmarks, and base typography)
     * `styles/triage.css` (cascade overrides, combinators, pseudo-selectors, and specificity rules)
3. Update your root `roadmap.html` navigation list to add a `Mini Topic 2.2` link pointing to `mini-topic-2-2/soc-triage.html`.

---

## Step 2: HTML5 Document Specification (`soc-triage.html`)
Build a **SOC Threat Feed & Firewall Triage Console** using clean semantic HTML5:

1. **Document Head (`<head>`):**
   * Standard HTML5 boilerplate (`<!DOCTYPE html>`, `<html lang="en">`, UTF-8 charset, viewport meta tag, and `<title>SOC Threat Feed &amp; Triage Console</title>`).
   * Link **both** stylesheets in `<head>` in this exact order:
     1. `styles/base.css`
     2. `styles/triage.css`

2. **Top Banner & Navigation (`<header>`):**
   * Add one `<h1>` (`SOC Threat Feed &amp; Firewall Triage Console`).
   * Add a `<nav>` with an unordered list (`<ul>` with `<li>` links) connecting to `../roadmap.html`, `../mini-topic-2-1/status-board.html`, `../mini-topic-2-1/typography-briefing.html`, and an in-page jump `#quick-audit`.

3. **Main Content (`<main>`):**
   * **Section 1 — Live Incident Feed (`<section>`):**
     * Create **4 sibling `<article class="incident-card">` elements** representing active security alerts (for example: SQLi Probe on `/login`, Unauthenticated Redis Port 6379, Expired TLS 1.1 Handshake, and Suspicious SSH Brute-Force).
     * Inside **each** `<article class="incident-card">`, place these elements in this exact sequence:
       1. An `<h2>` incident title containing an inline `<span class="badge">` severity label (e.g., `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`).
       2. **Two `<button>` elements** immediately following the `<h2>`: first `<button>Acknowledge Alert</button>`, followed immediately by `<button>Inspect Packet</button>`.
       3. A substantial **2–3 sentence `<p>`** describing the telemetry so multi-line text is visible.
       4. A second `<p>` containing an external `<a>` reference link (make at least two links point to URLs containing `owasp`, such as `https://owasp.org/www-community/attacks/SQL_Injection`, and others to `https://cve.org/`).
     * Below the 4 `<article>` cards (still inside Section 1), add **1 `<aside class="incident-card">`** containing an `<h3>` (`Scheduled Sensor Maintenance`) and a short `<p>` notice. *(This lets you compare `article.incident-card` vs. `.incident-card`!)*

   * **Section 2 — Quick Triage & Escalation Form (`<section id="quick-audit">`):**
     * Add an `<h2>` (`Quick Incident Escalation`) and a `<form action="#triaged" method="get">` containing:
       * Paired `<label>` + `<input type="text" id="analyst-id" name="analyst_id" placeholder="jfpmercado" required>`
       * Paired `<label>` + `<input type="password" id="soc-token" name="soc_token" placeholder="Enter session token" required>`
       * **Two checkboxes** (`type="checkbox"`) with paired `<label>` elements (`Isolate Affected VLAN` and `Notify Tier-3 AppSec`).
       * One submit button with a unique ID: `<button id="escalate-btn" type="submit">Lock &amp; Escalate Incident</button>`.

4. **Footer (`<footer>`):**
   * Add a `<footer>` containing:
     * A `<nav>` with a `<ul><li>` list linking back to `../roadmap.html` and `../mini-topic-1-5/summit-registration.html`.
     * **One direct-child link** placed immediately inside `<footer>` (outside `<nav>`): `<a href="https://owasp.org/www-project-top-ten/">OWASP Top 10 Reference</a>`.
     * A `<p>` copyright line with `&copy;`.

---

## Step 3: Multi-Stylesheet CSS Specification

### Part 1: `styles/base.css` (Base Theme, Descendants, Direct-Child & Inheritance)
1. **Canvas & Highlight (`body` and `::selection`):**
   * Style `body` with `background-color: #f8fafc;`, `color: rgb(15, 23, 42);`, and a clean sans-serif `font-family` stack.
   * Style `::selection` so any text you highlight on the page uses `background-color: #fef08a;` and `color: #0f172a;`.
2. **Selector List & Cascade Baseline (`h1, h2`):**
   * Use a comma selector list `h1, h2` to set a shared heading `font-family` and an initial text `color: #991b1b;` (crimson). *(We will override `h2` via the Cascade in `triage.css`!)*
3. **Header & Context-Aware Descendant Links (`header`, `header h1`, `header a`, `main a`, `footer a`):**
   * Give `header` `background-color: #0f172a;` and use `header h1` to set `color: #ffffff;`.
   * Instead of styling all `<a>` tags identically, use **descendant selectors** so links match each surface cleanly without pill backgrounds:
     * `header a`: `color: #7dd3fc; text-decoration: none; font-weight: 700;`
     * `main a`: `color: #0369a1; text-decoration: none; font-weight: 700;`
     * `footer a`: `color: #334155; text-decoration: none;`
4. **Direct-Child Combinator (`footer > a`):**
   * Use `footer > a` to target **only** the direct-child `OWASP Top 10 Reference` link inside `<footer>` (without affecting the links nested inside `footer nav ul li a`) and give it `color: #b45309; font-weight: 700;`.
5. **CSS Inheritance & Form Controls (`form` and `input, button`):**
   * Set `form { color: #1e3a8a; }` so `<label>` elements inherit deep navy text automatically.
   * Because `<input>` and `<button>` do **not** inherit `color` by default, add `input, button { color: inherit; }` so typed input text and button labels adopt `#1e3a8a` from `<form>` unless a more specific rule overrides them.

---

### Part 2: `styles/triage.css` (Cascade Overrides, Combinators, Pseudo-Selectors & Specificity)
1. **Cascade Source-Order Override (`h2`):**
   * Declare `h2 { color: #0f172a; font-size: 20px; }` in `triage.css`. Because `triage.css` is linked **after** `base.css`, this rule overrides `#991b1b` from `base.css` on all `<h2>` headings while leaving `<h1>` untouched.
2. **Compound Selector vs. Shared Class (`.incident-card` vs. `article.incident-card`):**
   * Give `.incident-card` (which matches both `<article>` and `<aside>`) `background-color: #fef3c7;` (soft amber) and `color: #78350f;`.
   * Override **only** the `<article>` cards using the compound selector `article.incident-card` (no space!) to give them `background-color: #ffffff;` and `color: #0f172a;`, leaving `<aside class="incident-card">` distinct in soft amber.
3. **Structural Zebra-Striping (`article.incident-card:nth-of-type(2n)`):**
   * Target every even `<article class="incident-card">` (`2nd` and `4th`) with `article.incident-card:nth-of-type(2n)` and set `background-color: #e2e8f0;`.
4. **Adjacent Sibling Combinator (`h2 + button`):**
   * Style **only** the first `<button>` immediately following an `<h2>` (`Acknowledge Alert`) using `h2 + button` with `background-color: #0284c7; color: #ffffff; font-weight: 700;`, leaving the adjacent `Inspect Packet` button in its secondary style.
5. **Attribute Selectors (`input[type="password"]` and `a[href*="owasp"]`):**
   * Target the password field with `input[type="password"]` and give it `background-color: #fee2e2; color: #991b1b;`.
   * Target any link whose `href` contains `"owasp"` using `a[href*="owasp"]` and give it `color: #9a3412; text-decoration: underline;`.
6. **Pseudo-Elements (`::first-letter` and `::first-line`):**
   * Style `article.incident-card p::first-letter` with `font-size: 24px; font-weight: 700; color: #1d4ed8;`.
   * Style `article.incident-card p::first-line` with `font-weight: 700;`.
7. **Pseudo-Classes & Property-Level Specificity Conflict (QuizFlex Review Target):**
   * Add `.incident-card button:hover` (specificity `0-2-1`) setting `background-color: #1e3a8a; color: #ffffff;`.
   * Right below it, add a broader rule `button:hover` (specificity `0-1-1`) setting `background-color: #15803d; letter-spacing: 1px;`.
   * *Observe what happens:* On `Acknowledge Alert` inside `.incident-card`, `.incident-card button:hover` wins the `background-color` conflict (`#1e3a8a` navy, not `#15803d` green), **while the non-conflicting `letter-spacing: 1px;` from `button:hover` still applies!** Meanwhile, hovering over `Inspect Packet` turns it `#15803d` green because `h2 + button` only targeted the first button.
   * Add `.incident-card button:active` with `background-color: #0f172a;`.
   * Add `input[type="checkbox"]:checked` with `outline: 2px solid #b91c1c;`.
8. **ID Specificity Trap & Clean Resolution (`#escalate-btn` — QuizFlex Review Target):**
   * Style `#escalate-btn` (`1-0-0`) with `background-color: #991b1b; color: #ffffff; font-weight: 700;`.
   * Notice that `button:hover` (`0-1-1`) cannot override `#escalate-btn`'s background color because `#id` (`1-0-0`) outweighs `button:hover` (`0-1-1`). Add `#escalate-btn:hover` (`1-1-0`) with `background-color: #7f1d1d;` so the button responds cleanly on hover without inline styles or `!important`.

---

## Step 4: Chrome DevTools Audit (Four Mandatory Checks)
Open `mini-topic-2-2/soc-triage.html` in Chrome via **Live Server** and inspect your work:
1. **Cascade Audit:** Inspect an `<h2>` inside `.incident-card` and confirm `base.css`'s `color: #991b1b;` appears **crossed out** beneath `triage.css`'s `color: #0f172a;`.
2. **`:hov` State & Property-Level Specificity Audit:** Select `Acknowledge Alert`, open the **`:hov`** panel in **Styles**, check **`:hover`**, and verify that `.incident-card button:hover` wins `background-color` (`#1e3a8a`) while `button:hover`'s `letter-spacing: 1px` still applies.
3. **Inheritance Audit:** Inspect `<input type="text" id="analyst-id">` in the **Computed** tab and confirm `color` resolved to `rgb(30, 58, 138)` inherited from `<form>`.
4. **Format & Push:** Run **Format Document** (`Shift + Alt + F` / `Shift + Option + F`) on all files in VS Code and push to GitHub.

## How to Submit
Paste your `soc-triage.html`, `styles/base.css`, and `styles/triage.css` code (plus a screenshot or note of your Chrome DevTools `:hov` and Cascade audit) into the chat for review!