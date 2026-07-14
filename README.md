# Personal Portfolio Website

## Project Overview
A personal portfolio website for **Harshit Sharma**, an aspiring Full Stack Web Developer and B.Tech Computer Science student. The goal of this project was to practice core HTML concepts — document structure, semantic tags, forms, attributes, and navigation — by building a real, usable single-page site with About, Skills, Projects, Achievements, and Contact sections.

## Setup Instructions
1. Download or clone this folder.
2. Make sure the following are present in the same directory:
   - `index.html`
   - `style.css`
   - `images/avatar.svg`
3. Open `index.html` directly in any modern browser (double-click it, or right-click → Open With → your browser). No build step or server is required.
4. To edit, open the folder in VS Code and edit `index.html` / `style.css` directly.

## Code Structure
```
portfolio/
├── index.html      # Main page: header, nav, all sections, contact form
├── style.css        # All styling (dark theme, layout, responsive rules)
├── README.md         # This file
└── images/
    └── avatar.svg    # Placeholder monogram avatar (no photo provided yet)
```

## HTML Concepts Used
- **Document structure**: `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>` with a proper `<title>` and `<meta>` description.
- **Semantic HTML**: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` are used instead of generic `<div>`s so the page structure is meaningful.
- **Headings & paragraphs**: `<h1>`–`<h3>` establish a content hierarchy; `<p>` holds body copy.
- **Attributes**: `id` for anchor targets (`#about`, `#skills`, etc.), `class` for styling hooks, `href` for links, `src`/`alt`/`width`/`height` on the image.
- **Links & navigation**: an in-page `<nav>` menu links to each section via `href="#id"` anchors; `mailto:` and `tel:` links in the hero and contact section.
- **Images**: `images/avatar.svg` is inserted with a descriptive `alt` attribute (it's a placeholder monogram since no photo was provided yet — swap it for a real photo anytime by replacing the file or updating the `src`).
- **Forms**: the Contact section has a real `<form>` with `<label>`-linked `<input type="text">`, `<input type="email">`, and `<textarea>`, plus `required` validation attributes and a submit `<button>`.
- **Lists**: `<ul>`/`<li>` for education entries, skills, and achievements.

## Personalization Notes
- Content (profile, education, skills, projects, achievements, contact info) was taken directly from the resume provided.
- No photo was supplied, so the avatar is a generated SVG monogram ("HS") — replace `images/avatar.svg` with a real photo file and update the `<img src>` in `index.html` whenever you're ready.
- The contact form currently submits to `#` (no backend) — connect it to a form service (e.g. Formspree) or a backend endpoint when one is available.

## Testing Notes
- Verified in-browser: nav links scroll to correct sections, form fields show required-field validation on empty submit, layout reflows correctly at mobile widths (~375px) and desktop widths.
- Recommended: run through the [W3C HTML Validator](https://validator.w3.org/) before final submission.
