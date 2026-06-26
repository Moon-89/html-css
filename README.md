# Wanderlust — Travel Blog Layout

A framework-free, semantic, responsive travel-blog page built with
`index.html` and `style.css`. Open `index.html` in any browser — no build step.

## Layout

Five semantic sections — header, navigation bar, sidebar, main content, footer:

```
┌──────────────── header ────────────────┐
├────────────────  nav  ──────────────────┤
│ sidebar │        main content           │   ← Flexbox (side by side)
├──────────────── footer ─────────────────┤
```

- **Overall page** → **CSS Grid** (`grid-template-areas`)
- **Sidebar + main content** → **Flexbox**
- The featured article's **★ Featured** badge → `position: absolute` inside a
  `position: relative` content box
- Consistent **margin / padding / border** with `box-sizing: border-box`
- **Responsive** → under 768px everything collapses to a single column

## Run it

```bash
start index.html      # Windows
open index.html       # macOS
xdg-open index.html   # Linux
```

## Files

```
.
├── index.html   # semantic markup (real travel-blog content)
├── style.css    # grid + flexbox + positioning + box model
└── README.md
```

Built with plain HTML5 and CSS3 — no frameworks, no JavaScript.
