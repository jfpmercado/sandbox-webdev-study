# Coding Exercise 2.1B: Hex/RGB Colors, Typography Stacks & WCAG Contrast (Spec-Only)

## Rules of Engagement (Phase 2 Mode)

* **Zero Starter Code:** Write 100% of the HTML5 and CSS3 files yourself from scratch—no templates or pre-written tags.
* **Color System Constraint:** Use **only** Hexadecimal (`#RRGGBB` and 3-digit shorthand `#RGB`) and `rgb(r, g, b)` color values. Do **not** use any English named colors (`white`, `black`, `gold`, etc.).
* **Selector Constraint:** Use **only** element selectors (`body`, `header`, `h1`, `h2`, `h3`, `p`, `a`, `span`, `del`, `ul`, `ol`, `li`, `footer`). Save `.class`, `#id`, and descendant selectors for Mini-Topic 2.2.
* **No Inline or Internal CSS:** Keep all styles inside your external `.css` file.

## Step 1: Workspace Setup

1. Inside your existing `mini-topic-2-1` folder, create:
   * A new HTML file named `typography-briefing.html`
   * A new stylesheet inside `styles/` named `briefing.css`
2. Update your root `roadmap.html` navigation list (or link from `status-board.html`) so both Phase 2.1 pages are reachable.

## Step 2: HTML5 Document Specification (`typography-briefing.html`)

Build an **OWASP & Infrastructure Security Briefing** page using clean semantic HTML5:

1. **Document Head:**
   * Full HTML5 boilerplate (`<!DOCTYPE html>`, `<html lang="en">`, `<head>` with UTF-8 charset and responsive viewport meta tags).
   * Set `<title>` to `OWASP & Infrastructure Security Briefing`.
   * Connect `styles/briefing.css` using a `<link>` element in `<head>`.
2. **Header & Navigation (`<header>`):**
   * Add one `<h1>` with the title `OWASP & Infrastructure Security Briefing`.
   * Add a `<nav>` containing an unordered list (`<ul>` with `<li>` items) linking to `../roadmap.html`, `status-board.html`, and `../mini-topic-1-5/summit-registration.html`.
3. **Main Content (`<main>` containing one `<article>`):**
   * **Section 1 — Executive Threat Summary (`<section>`):**
     * Add an `<h2>` heading (`Injection & Unvalidated Input Risks`).
     * Write **two substantial `<p>` paragraphs** (at least 3–4 full sentences each so multi-line spacing is clearly visible) explaining why client-side HTML5 form validation must be backed by server-side sanitization and parameterized SQL queries.
     * Inside those paragraphs, wrap technical keywords (such as `PDO`, `htmlspecialchars()`, `SQLi`, and `CSRF`) in inline `<span>` elements.
   * **Section 2 — Deprecated vs. Active Security Practices (`<section>`):**
     * Add an `<h2>` heading (`Cryptographic & Transport Advisories`).
     * Add an `<h3>` subheading (`Protocol & Hashing Standards`).
     * Add an unordered list (`<ul>`) with **3 `<li>` items** comparing outdated vs. modern standards. Inside the first two list items, wrap the obsolete practice inside a `<del>` element (for example, storing passwords with unsalted MD5 hashes, or transmitting login credentials over plaintext HTTP).
   * **Section 3 — Pre-Deployment Verification Checklist (`<section>`):**
     * Add an `<h2>` heading (`Pre-Deployment Audit Steps`).
     * Add an ordered list (`<ol>`) with **3 `<li>` steps** for verifying a web app before production release.
     * Add a `<p>` containing an external `<a>` hyperlink pointing to the OWASP Top 10 project (`https://owasp.org/www-project-top-ten/`).
4. **Footer (`<footer>`):**
   * Add a `<footer>` containing a `<p>` copyright notice with `&copy;`.

## Step 3: CSS Styling Specification (`styles/briefing.css`)

Write clean, semicolon-terminated CSS rules in `styles/briefing.css` matching these exact visual and typographic specifications:

1. **Page Canvas (`body`):**
   * Set `background-color` to soft cool off-white `#f4f6f9`.
   * Set foreground text `color` using `rgb()` to deep slate `rgb(24, 34, 48)`.
   * Set default `font-family` to `"Inter", Verdana, Arial, sans-serif`.
2. **Banner (`header` and `h1` — Font Stack Priority Target):**
   * Give `header` a deep navy `background-color` of `#0f172a`.
   * Style `h1` with a 3-digit Hex shorthand text `color` of `#fff`, `font-size` of `32px`, `font-weight` of `700`, `letter-spacing` of `1px`, `text-align` set to `center`, and a `font-family` stack starting with `"Segoe UI", "Helvetica Neue", Arial, sans-serif`.
3. **WCAG-Compliant Global Links (`a` — Fixing the 2.1A Contrast Trap):**
   * Because `<a>` elements appear inside *both* the dark `#0f172a` header and the light `#f4f6f9` main body, give `a` a light sky-blue pill `background-color` of `#e0f2fe` and a deep ocean-blue text `color` of `#0369a1` (achieving a contrast ratio above $5:1$ everywhere on the page).
   * Remove the default underline with `text-decoration` set to `none`, and set `font-weight` to `700`.
4. **Section Headings (`h2` and `h3`):**
   * Style `h2` with a `rgb()` background color of `rgb(226, 232, 240)`, text `color` of `#0f172a`, `font-size` of `24px`, and `letter-spacing` of `1px`.
   * Style `h3` with text `color` of `#1e3a8a`, `font-size` of `18px`, `font-weight` of `700`, and `letter-spacing` of `2px`.
5. **Paragraph Readability (`p` — Unitless `line-height` Target):**
   * Set `font-size` to `16px` and a **unitless** `line-height` multiplier of `1.75` (producing a calculated line box height of $16\text{px} \times 1.75 = 28\text{px}$).
6. **Inline Code Badges (`span`) & Deprecated Strikethroughs (`del`):**
   * Style `span` with a monospace `font-family` stack (`"JetBrains Mono", "Fira Code", Consolas, monospace`), `font-size` of `14px`, `font-weight` of `700`, soft amber `background-color` of `#fef3c7`, and dark bronze text `color` of `#78350f`.
   * Style `del` with `text-decoration` set to `line-through` and crimson text `color` of `#b91c1c`.
7. **Footer (`footer` — 3-Digit Hex Shorthand Target):**
   * Style `footer` with 3-digit Hex shorthand `background-color` of `#ddd`, text `color` of `#222`, `font-size` of `14px`, and `text-align` set to `center`.

## Step 4: Chrome DevTools Audit (Three Mandatory Checks)

Open `mini-topic-2-1/typography-briefing.html` in Chrome via **Live Server** and inspect your work:

1. **Computed `line-height` Verification (QuizFlex Review Target):**
   * Right-click one of your `<p>` paragraphs $\rightarrow$ **Inspect** $\rightarrow$ open the **Computed** tab $\rightarrow$ locate `line-height` and confirm Chrome computed it to **`28px`** ($16\text{px} \times 1.75$).
2. **Rendered Font Stack Verification (QuizFlex Review Target):**
   * In the **Computed** tab for `<h1>` and `<p>`, scroll all the way down to **Rendered Fonts** and check which exact font from your fallback stack your Linux system selected (e.g., `Arial` or `DejaVu Sans`).
3. **WCAG AA Contrast Check (`4.5:1` Minimum):**
   * In the **Styles** panel, click the color square next to `color` on `p`, `h2`, `span`, `del`, and `a` to open Chrome's Color Picker and verify every single text element meets the **$4.5:1$ WCAG AA** contrast threshold.
4. **Format & Push:** Run **Format Document** (`Shift + Alt + F` / `Shift + Option + F`) in VS Code and push to GitHub.

## How to Submit

Paste your `typography-briefing.html` and `styles/briefing.css` code (plus a screenshot or note of your Chrome DevTools **Computed `line-height`** and **Rendered Fonts** findings) into the chat for review!