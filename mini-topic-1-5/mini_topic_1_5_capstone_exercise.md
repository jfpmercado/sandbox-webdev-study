# Phase 1 Capstone Exercise (Mini-Topic 1.5): Full-Stack & AppSec Summit Portal

## Goal

Build a complete, valid HTML5 registration portal from scratch—combining every form element and validation constraint from Mini-Topic 1.5 with **targeted stress-tests of every concept you missed in earlier Phase 1 QuizFlexes and code reviews** (nested lists, void `<img>` elements, semantic landmarks, `<p>` vs. `<div>` nesting, `<nav><ul><li>` structure, and `<thead>`/`<tbody>` table boundaries).

## Step 1: Set Up Your Workspace & Cross-Site Navigation

1. Inside your `sandbox-webdev-study` repository, create a new subfolder named `mini-topic-1-5`.
2. Inside `mini-topic-1-5`, create `summit-registration.html` with a complete HTML5 boilerplate (`<!DOCTYPE html>`, `<html lang="en">`, `<head>` with `<meta charset="UTF-8">`, `<meta name="viewport" ...>`, and a descriptive `<title>`, followed by `<body>`).
   * *Checkpoint (QuizFlex 1.1 Weakness):* Remember that `<!DOCTYPE html>` is a standalone HTML5 flag (not a container tag), and `<title>` prevents the browser tab from falling back to the raw filename.
3. Build a semantic `<header>` containing:
   * **Exactly one** `<h1>` (`Philippine Full-Stack &amp; AppSec Summit 2026`).
   * A `<nav>` containing a proper `<ul>` with `<li>` links to `../roadmap.html`, `../mini-topic-1-1/profile.html`, `../mini-topic-1-3/dev-notes.html`, `../mini-topic-1-4/curriculum-matrix.html`, and an in-page jump `#register-form`.
   * *Checkpoint (Exercise 1.4 Weakness):* Never place `<li>` directly inside `<nav>`—always wrap `<li>` items inside `<ul>` or `<ol>`.
4. Update your root `roadmap.html` `<nav>` list to include `mini-topic-1-5/summit-registration.html` so all five Phase 1 mini-topics connect cleanly.

## Step 2: Build the Summit Overview & Schedule (`<main>`, `<article>`, Lists, Media & Table)

Inside `<main>`, create an `<article>` with two `<section>` blocks before the registration form:

### Section A: Summit Tracks & Format (`<section>`)
1. **Valid 2-Level Nested List (QuizFlex 1.2 Weakness):**
   * Create a parent `<ul>` of Summit Tracks (`Frontend &amp; UI Architecture` and `Backend &amp; AppSec Engineering`).
   * Inside each parent `<li>` (**before** its closing `</li>` tag!), nest a sub-list (`<ul>` or `<ol>`) listing 2–3 specific workshops.
2. **Void Image in `<figure>` (QuizFlex 1.2 Weakness):**
   * Embed an event banner or speaker portrait `<img>` (with `src` and descriptive `alt`) inside `<figure>`, followed by `<figcaption>`.
   * *Check:* `<img>` is a **void element**—no `</img>` closing tag and no text placed inside it.
3. **Inline `<span>`, Entities & Valid Block Nesting (Exercise 1.3 Weakness):**
   * Write a `<p>` explaining the registration process using HTML entity codes (`&lt;form&gt;`, `&amp;`, `&lt;input&gt;`) and an inline `<span>` status badge (e.g., `<span>Early Bird Open</span>`).
   * *Check:* Keep `<div>` elements *outside* `<p>` tags—never nest a block `<div>` inside `<p>`.

### Section B: Workshop Schedule Matrix (`<section>`)
Build a 4-column `<table>` with strict semantic boundaries:
1. **`<thead>` (Exercise 1.4 Weakness — close `</thead>` BEFORE `<tbody>` opens!):**
   * **Row 1 (`<tr>`):** `<th rowspan="2">Track</th>`, `<th colspan="2">Workshop Schedule</th>`, `<th rowspan="2">Seat Cap</th>`.
   * **Row 2 (`<tr>`):** Two `<th>` sub-headers (`Morning Session` and `Afternoon Lab`) wrapped inside `<tr>`.
2. **`<tbody>`:**
   * Add 3 `<tr>` rows for your tracks. In one row where the Afternoon Lab is unscheduled, include an **empty `<td></td>`** in column 3 so the `Seat Cap` in column 4 stays properly aligned.
3. **`<tfoot>`:**
   * Add a summary `<tr>` using `<td colspan="3"><b>Total Summit Capacity</b></td>` followed by a `<td>` total.

## Step 3: Build the Multi-Control Registration Form (`<section id="register-form">`)

Inside `<main>`, add `<section id="register-form">` with an `<h2>` heading (`Attendee Registration`) and create a `<form>` configured like this:

```html
<form action="#submitted" method="get">
```

*(Using `action="#submitted"` and `method="get"` lets you submit the form locally in Chrome and immediately inspect the real URL query string in the address bar without hitting a 404!)*

Include **all** of the following grouped controls—every single input must have a unique `id`, a matching `<label for="...">`, and a clean `name` attribute:

1. **Attendee Credentials (`div`-grouped rows):**
   * **Full Name:** `<input type="text" id="full-name" name="full_name" placeholder="Juan Dela Cruz" required minlength="3" maxlength="50">`
   * **Email Address:** `<input type="email" id="email" name="email" placeholder="juan@example.com" required>`
   * **Portal Passcode:** `<input type="password" id="passcode" name="passcode" required minlength="8" maxlength="24">`
   * **GitHub / Portfolio URL:** `<input type="url" id="portfolio" name="portfolio_url" placeholder="https://github.com/username">`
2. **Primary Summit Track (Radio Buttons):**
   * Create **3 radio buttons** (`type="radio"`) all sharing `name="track"`.
   * Give each radio button its own unique `id` (`track-fe`, `track-laravel`, `track-appsec`), a matching `<label for="...">`, and a distinct `value` (`value="frontend"`, `value="laravel"`, `value="appsec"`). Add `required` to the first radio input.
   * *Check:* Verify that submitting sends `track=appsec` (never `track=on`).
3. **Role, Experience & Security Readiness (`<select>`, `number`, `range`):**
   * **Current Role (`<select>`):** `<select id="role" name="role" required>` starting with a placeholder `<option value="">-- Select Your Role --</option>`, followed by at least 4 `<option value="...">` choices (`student`, `neteng`, `backend`, `fullstack`).
   * **Years in IT / Coding (`number`):** `<input type="number" id="years-exp" name="years_exp" min="0" max="40" step="1" required>`
   * **Web Security Confidence (`range`):** `<input type="range" id="sec-level" name="sec_level" min="1" max="10" step="1" value="5">`
4. **Optional CTF Lab & Mandatory Agreement (Checkboxes):**
   * **Capture-The-Flag Lab:** `<input type="checkbox" id="lab-ctf" name="lab_ctf" value="yes">` (unchecked by default).
   * **Code of Conduct Agreement:** `<input type="checkbox" id="agree-coc" name="agree_coc" value="accepted" required>` (must be checked to submit).
5. **Capstone App Pitch (`<textarea>`):**
   * `<textarea id="pitch" name="project_pitch" rows="4" cols="45" placeholder="Briefly describe the full-stack app you want to build..." required minlength="20" maxlength="300"></textarea>`
6. **Submit vs. Non-Submit Buttons:**
   * Add `<button type="submit">Register for Summit</button>` to validate and submit the form.
   * Right beside it inside `<form>`, add `<button type="button">Check Seat Availability</button>` so you can verify that `type="button"` does **not** trigger form submission.

## Step 4: Add `<aside>` Security Note & `<footer>`

1. Still inside `<main>` (after `</article>`), add a tangential `<aside>` with an `<h3>` (`Security Engineering Note: Client vs. Server Validation`) and a short `<p>` explaining why HTML5 attributes (`required`, `minlength`, `type="email"`) improve UX in the browser, but why your backend PHP/Laravel server must still re-validate and sanitize every submitted `name` key.
2. Below `</main>`, add a semantic `<footer>` with `<p>&copy; 2026 John Francis Mercado &mdash; Phase 1 HTML5 Capstone</p>`.

## Step 5: Stress-Test in Chrome & Submit

1. Open `summit-registration.html` in Chrome via **Live Server** and run these 4 checks:
   * **Label Click Test:** Click every single `<label>` on the page (including all 3 radio labels and 2 checkbox labels) to confirm every one focuses or toggles its paired control.
   * **Button Type Test:** Click `Check Seat Availability` (`type="button"`) and confirm nothing submits.
   * **Validation Gate Test:** Click `Register for Summit` with blank/invalid inputs (short name, bad email, short password, unchecked Code of Conduct) and confirm Chrome blocks submission at each step.
   * **Query-String Audit:** Fill out the form completely (leaving `Capture-The-Flag Lab` unchecked), click `Register for Summit`, and inspect the URL bar—verify that every `name=value` pair appears cleanly, `track` sends your chosen value (not `on`), and `lab_ctf` is omitted when unchecked.
2. Run **Format Document** (`Shift + Alt + F` / `Shift + Option + F`) in VS Code and push your work to GitHub.

## How to Submit

Paste your complete `summit-registration.html` (and updated `roadmap.html`) into the chat along with the query string Chrome generated when you submitted the form!