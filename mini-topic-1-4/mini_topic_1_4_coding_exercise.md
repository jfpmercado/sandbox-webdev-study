# Coding Exercise 1.4: Building a Full-Stack Curriculum & Stack Matrix

## Goal

Build two semantic HTML5 data tables from scratch—practicing `<table>`, `<tr>`, `<th>`, `<td>`, semantic sections (`<thead>`, `<tbody>`, `<tfoot>`), empty-cell column alignment, and multi-row/multi-column headers (`rowspan` and `colspan`)—while keeping page navigation in semantic layout landmarks rather than layout tables.

## Step 1: Set Up Your Workspace

1. Inside your `sandbox-webdev-study` repository, create a new subfolder named `mini-topic-1-4`.
2. Inside `mini-topic-1-4`, create a new file named `curriculum-matrix.html` with the standard HTML5 boilerplate (`!` + `Tab`) and a descriptive `<title>` (for example, `Full-Stack Curriculum Matrix`).
3. Add a semantic `<header>` with an `<h1>` and a `<nav>` linking back to your existing pages (`../roadmap.html`, `../mini-topic-1-1/profile.html`, and `../mini-topic-1-3/dev-notes.html`), plus a `<main>` wrapper for your tables and a `<footer>` at the bottom.
   * *Why this matters:* Notice that `<header>`, `<nav>`, `<main>`, and `<footer>` handle your page structure, reserving `<table>` strictly for two-dimensional tabular data.
4. *(Optional)* Add a link to `mini-topic-1-4/curriculum-matrix.html` inside your root `roadmap.html` navigation list.

## Step 2: Table 1 — Full-Stack Study Tracker (`<thead>`, `<tbody>`, `<tfoot>` & Empty Cells)

Inside `<main>`, create a `<section>` with an `<h2>` heading (`Phase-by-Phase Study Plan`) and build a **4-column data table**:

1. **Table Header (`<thead>`):**
   * Wrap a `<tr>` inside `<thead>`, containing four `<th>` header cells:
     * `Phase & Topic`
     * `Core Focus`
     * `Est. Hours`
     * `Target Milestone`
   * *Watch out:* Remember that `<th>` defines a header cell—it does **not** start a row on its own, so all four `<th>` tags must sit inside a single `<tr>`.
2. **Table Body (`<tbody>`):**
   * Add `<tbody>` with **5 to 6 rows (`<tr>`)** covering your roadmap phases (for example: `Phase 1: HTML5`, `Phase 2: Raw CSS`, `Phase 3: Bootstrap 5`, `Phase 4: JS & jQuery`, `Phase 6–7: PHP, MySQL & Security`, and `Phase 8: Laravel`).
   * **Column Alignment Practice:** In at least one row where a middle column value isn't applicable yet (for example, `Est. Hours` is still TBD), include an **empty `<td></td>`** in that column so the `Target Milestone` cell in column 4 stays properly aligned under its header!
3. **Table Footer (`<tfoot>`):**
   * Add a `<tfoot>` section at the bottom of the table with a summary `<tr>`:
     * Use `<td colspan="2"><b>Total Planned Study Hours</b></td>` to span the first two columns, followed by a `<td>` with your combined hour estimate and a `<td>` for your overall goal (such as `CIIT Capstone Ready`).

## Step 3: Table 2 — Backend Stack Comparison (`rowspan` & `colspan`)

Create a second `<section>` below Table 1 with an `<h2>` heading (`Backend & Security Stack Comparison`) and build a **4-column comparison table** with a **two-row header**:

1. **Two-Row `<thead>` Structure:**
   * **Row 1 (`<tr>`):**
     * `<th rowspan="2">Backend Stack</th>` (spans 2 rows tall on the left)
     * `<th colspan="2">Core Architecture</th>` (spans 2 columns wide in the center)
     * `<th rowspan="2">Key Security Focus</th>` (spans 2 rows tall on the right)
   * **Row 2 (`<tr>`):**
     * Add **only 2 `<th>` elements** (`View / Template Layer` and `Database / ORM`) so they tuck neatly underneath `Core Architecture`.
2. **Comparison Rows (`<tbody>`):**
   * Add `<tbody>` with **3 rows (`<tr>`)**, each containing **4 `<td>` cells**:
     * Row 1: `PHP 8 + Laravel` | `Blade Templates` | `MySQL + Eloquent ORM` | `Prepared Statements, CSRF & Escaping`
     * Row 2: `C# + ASP.NET MVC` | `Razor Views` | `SQL Server + Entity Framework` | `Parameterized Queries & Anti-Forgery Tokens`
     * Row 3: `Node.js + Express` | `EJS / REST JSON` | `MySQL Driver` | `Input Validation & Parameterized SQL`

## Step 4: Inspect, Format & Submit

1. Open `curriculum-matrix.html` in Chrome via **Live Server**, right-click inside each table, and choose **Inspect** to verify that `<thead>`, `<tbody>`, `<tfoot>`, and every `<tr>` cell count line up cleanly.
2. Run **Format Document** (`Shift + Alt + F` / `Shift + Option + F`) in VS Code and push your new folder to GitHub.

## How to Submit

When both tables render cleanly in Chrome, **paste your `curriculum-matrix.html` code (and updated `roadmap.html` if edited) into the chat** for review!