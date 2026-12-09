# Coding Exercise 2.1A: External Stylesheets & Color Architecture (Spec-Only)

## Rules of Engagement (Phase 2 Mode)
* **Zero Starter Code:** You will author 100% of the HTML5 and CSS3 files yourself from scratch.
* **Scope Constraint:** Use **only** CSS concepts covered in the first five lectures of *CSS: The Very Basics* — external stylesheets (`<link>`), element selectors, `color`, `background-color`, and **named CSS colors** (save classes, IDs, hex/RGB codes, and typography properties for Part B and Mini-Topic 2.2).
* **No Inline or Internal CSS:** Do **not** use `<style>` tags or `style="..."` attributes anywhere in your HTML.

---

## Step 1: Repository & Folder Setup

1. Inside your `sandbox-webdev-study` repository, create a new folder named `mini-topic-2-1`.
2. Inside `mini-topic-2-1`, create:
   * An HTML file named `status-board.html`
   * A subfolder named `styles` containing an empty stylesheet named `board.css`
3. Update your root `roadmap.html` navigation list so it includes a relative link to `mini-topic-2-1/status-board.html`.

---

## Step 2: HTML5 Document Specification (`status-board.html`)

Build a **Network & AppSec Service Status Board** using clean, semantic HTML5:

1. **Document Head:**
   * Full HTML5 boilerplate (`<!DOCTYPE html>`, `<html lang="en">`, `<head>`, `<meta charset="UTF-8">`, `<meta name="viewport" ...>`).
   * Set `<title>` to `Network & AppSec Status Board`.
   * Connect `styles/board.css` inside `<head>` using a `<link>` element with `rel="stylesheet"` and the proper relative `href` path into your `styles` subfolder.
2. **Header & Navigation (`<header>`):**
   * Add one `<h1>` with the text `Core Infrastructure & AppSec Monitor`.
   * Add a `<nav>` containing an unordered list (`<ul>` with `<li>` items) linking back to `../roadmap.html` and `../mini-topic-1-5/summit-registration.html`.
3. **Main Content (`<main>`):**
   * **Section 1 (`<section>`):**
     * Add an `<h2>` heading (`Active Gateway Nodes`).
     * Write **two `<p>` elements** describing node telemetry (for example, Manila Edge Firewall and Primary Laravel API). Inside each `<p>`, wrap a short status tag in an inline `<span>` element (such as `OPERATIONAL` or `ELEVATED LATENCY`).
     * Below the paragraphs, add **two `<button>` elements** (`Refresh Telemetry` and `Run Port Audit`).
   * **Section 2 (`<section>`):**
     * Add an `<h2>` heading (`Incident Response Protocol`).
     * Add an ordered list (`<ol>`) with **3 `<li>` steps** outlining your triage workflow.
     * Add a `<p>` containing an external `<a>` link pointing to the MDN CSS Reference (`https://developer.mozilla.org/en-US/docs/Web/CSS/Reference`).
4. **Footer (`<footer>`):**
   * Add a `<footer>` containing a `<p>` copyright notice with `&copy;`.

---

## Step 3: CSS Styling Specification (`styles/board.css`)

Write CSS rules in `styles/board.css` using **element selectors**, `color`, `background-color`, and **named CSS colors** to meet these visual and UI/UX contrast targets:

1. **Page Canvas (`body`):**
   * Set a soft light `background-color` (such as `whitesmoke` or `aliceblue`) and a dark, high-contrast foreground text `color` (such as `darkslategray` or `midnightblue`).
2. **Top Banner (`header` and `h1`):**
   * Give `header` a dark `background-color` (such as `midnightblue` or `darkslategray`) and give `h1` a crisp light text `color` (such as `white` or `ivory`).
   * Style `a` elements so hyperlinks remain readable against both the dark header and the light main section (for example, pairing a medium-light `background-color` or choosing a high-contrast text `color` like `teal` or `gold`).
3. **Block vs. Inline Background Experiment (`h2` vs. `span` — QuizFlex Review Target):**
   * Style `h2` (a **block-level** element) with a distinct `background-color` (such as `lightsteelblue` or `powderblue`) and dark text `color` (`midnightblue`).
   * Style `span` (an **inline** element) with a badge `background-color` (such as `gold` or `palegreen`) and dark text `color` (`black` or `darkslategray`).
4. **Interactive Controls (`button`):**
   * Override the browser's default gray button look by giving all `button` elements a bold `background-color` (such as `teal` or `indigo`) and high-contrast light text `color` (`white`).
5. **Footer (`footer`):**
   * Give `footer` a subtle contrasting `background-color` (such as `lightgray` or `gainsboro`) and dark text `color`.

---

## Step 4: Browser & DevTools Verification

Open `mini-topic-2-1/status-board.html` in Chrome via **Live Server** and verify these three behaviors:

1. **Block vs. Inline Width Check:** Inspect an `<h2>` and a `<span>` in Chrome DevTools—confirm that `<h2>`'s `background-color` stretches across the entire horizontal width of the page, while `<span>`'s `background-color` wraps tightly around only its characters.
2. **"CSS Off" Persistence Check (QuizFlex Review Target):** Temporarily wrap your `<link>` tag inside an HTML comment (`<!-- ... -->`), save, and reload Chrome. Verify that all headings, lists, links, buttons, and text remain visible with browser default rendering, then restore the `<link>` tag.
3. **Format & Push:** Run **Format Document** (`Shift + Alt + F` / `Shift + Option + F`) on both files in VS Code and push to GitHub.

## How to Submit

Paste your `status-board.html` and `styles/board.css` code (plus your updated `roadmap.html`) into the chat when you're ready for review!