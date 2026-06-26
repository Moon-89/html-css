# Static Multi-Section Layout — HTML & CSS

A framework-free, semantic, responsive page layout built with `index.html` and
`style.css`. Open `index.html` in any browser — no build step.

## Structure

The page has five semantic sections:

```
┌──────────────── header ────────────────┐
├────────────────  nav  ──────────────────┤
│  sidebar  │        main content          │   ← Flexbox (side by side)
├──────────────── footer ─────────────────┤
```

The **overall page** is laid out with **CSS Grid** (`grid-template-areas`),
while the **sidebar + main content** sit horizontally using **Flexbox**.

## What it demonstrates

| Requirement | Where |
| --- | --- |
| Semantic multi-section layout | `<header>`, `<nav>`, `<aside>`, `<main>`, `<footer>` |
| CSS Grid for the overall page | `.page { display: grid; grid-template-areas: … }` |
| Flexbox for sidebar + content | `.body-wrap { display: flex }`, plus the navbar |
| Absolute vs relative positioning | `.content` is `position: relative`; the `.badge` inside it is `position: absolute` (pinned to the content's top-right corner) |
| Margin, padding & box model | `box-sizing: border-box` globally; explicit margin/padding/border on every section and card |
| Responsive — one column | Under 768px the sidebar/content stack and the nav goes vertical |

## Run it

```bash
start index.html      # Windows
open index.html       # macOS
xdg-open index.html   # Linux
```

## Files

```
.
├── index.html   # semantic markup
├── style.css    # grid + flexbox + positioning + box model
└── README.md
```

Built with plain HTML5 and CSS3 — no frameworks, no JavaScript.
