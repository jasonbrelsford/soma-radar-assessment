# Core Principles of Soma's AT Training — Radar Self-Assessment

A lightweight, stateless single-page web app (`index.html`) for visual radar/spider chart self-assessments with an optional **Student vs. Instructor** comparative overlay—no database or backend required.

## What's Included
- `index.html` — The complete interactive web app (HTML, CSS, JavaScript, Canvas rendering, URL-based sharing, PNG export, Print/PDF, and customizable elements/rings).
- `README.md` — Setup and GitHub Pages deployment instructions.

## Features
- **Click-to-rate concentric wheel:** Tap or click directly on any ring along a spoke to place a dot.
- **Comparative overlay:** Toggle between **Student Self-Assessment** (teal) and **Instructor Overlay** (amber).
- **Zero-database sharing:** Click **Copy Shareable Link** to encode all scores (and custom labels, if modified) directly into the URL query string.
- **Export:** Download as a PNG or print/save as PDF.

## Deploy to GitHub Pages
```bash
git init -b main
git add index.html README.md
git commit -m "Add interactive Soma AT radar self-assessment"
git remote add origin https://github.com/jasonbrelsford/soma-radar-assessment.git
git push -u origin main
```

Then in your GitHub repository go to **Settings > Pages**, set **Branch** to `main` and `/ (root)`, and click **Save**. Your live URL will be:
`https://jasonbrelsford.github.io/soma-radar-assessment/`
