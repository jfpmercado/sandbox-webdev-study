# Coding Exercise 1.2: Building a Connected Two-Page Mini-Site

## Goal

Expand your `sandbox-webdev-study` project from a single page into a connected two-page mini-site using ordered and unordered lists, valid nested sub-lists, relative and external links, accessible `<img>` elements, HTML comments, and VS Code auto-formatting.

## Step 1: Create a Second Page in Your Project Folder

1. Inside your `sandbox-webdev-study` folder, create a second valid HTML5 file named `roadmap.html` (right alongside your existing `profile_2.html`—or rename `profile_2.html` to `profile.html` if you prefer a cleaner filename).
2. Add the full HTML5 boilerplate (`<!DOCTYPE html>`, `<html lang="en">`, `<head>`, `<title>`, and `<body>`) to `roadmap.html`.

## Step 2: Connect Both Pages with Relative Links (`<a>`)

1. On your **Profile page**, add a navigation link pointing to `roadmap.html` using a relative file path (for example, `View My Full-Stack Roadmap`).
2. On **`roadmap.html`**, add a link pointing back to your Profile page (`Go Back to Profile`).
3. Also on your Profile page, embed an **external link** inside a sentence (for example, linking to your GitHub profile `https://github.com/jfpmercado` or MDN Web Docs).
   * *Check:* Make sure you include `https://` so the browser treats it as an external URL rather than a local file, and notice how `<a>` sits inline inside your sentence without forcing a line break.

## Step 3: Build Ordered, Unordered & Nested Lists

On `roadmap.html`, add two lists:

1. **Sequential Learning Phases (`<ol>`):**
   * Use an **ordered list** for the sequence of phases you are studying (for example: `HTML Foundations`, `Raw CSS Mastery`, `Bootstrap 5`, `JavaScript & jQuery`, `PHP, MySQL & Web Security`, `Laravel`).
2. **Tech Stack Breakdown (`<ul>` with a Nested Sub-List):**
   * Use an **unordered list** for categories such as `Frontend Tools` and `Backend & Security Tools`.
   * Inside each category's `<li>`, nest a sub-list (`<ul>` or `<ol>`) listing specific technologies (such as `HTML5`, `CSS3`, `Bootstrap 5` under Frontend, and `PHP`, `MySQL`, `Laravel` under Backend).
   * *Watch out:* Remember that a nested list must go **inside** the parent `<li>` element *before* its closing `</li>` tag!

## Step 4: Embed an Image (`<img>`) Properly

1. Create an `images` subfolder inside `sandbox-webdev-study` and place an image inside it (an avatar, a tech logo, or any photo on your computer), **or** use a direct image URL from the web.
2. Add an `<img>` element to your Profile page with:
   * `src` pointing to your relative subfolder path (e.g., `images/your-photo.jpg`) or external URL.
   * A clear, descriptive `alt` attribute describing the image.
3. Because `<img>` is a **void element** (no closing `</img>` tag and no inner text), place any visible caption text in a separate `<p>` tag below the image rather than trying to wrap text inside `<img>`.
   * *Quick experiment:* Temporarily misspell the filename in `src` by one letter and refresh Chrome to verify your `alt` fallback text appears, then restore the correct filename.

## Step 5: Organize with Comments & Auto-Format

1. Add at least **two HTML comments** (`<!-- ... -->`) in your files to label major sections (such as `<!-- Navigation Links -->` or `<!-- Tech Stack Nested List -->`).
2. Run VS Code's **Format Document** shortcut (`Shift + Alt + F` on Windows / `Shift + Option + F` on Mac) on both files to tidy up your indentation, save your work, and push your changes to GitHub.

## How to Submit

When both pages work and link back and forth cleanly in Chrome, **paste the code for both your Profile page and `roadmap.html` into the chat**. I'll review your markup—especially your nested lists, relative paths, and image tags—before we wrap up Phase 1!