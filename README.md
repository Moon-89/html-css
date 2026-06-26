# DevWeekends — CSS Layout Showcase

A single-page, framework-free static site built to practice and demonstrate the
core CSS layout skills. Open `index.html` in any browser — no build step.

## Live preview

Just open the file:

```bash
# from the repo root
start index.html      # Windows
open index.html       # macOS
xdg-open index.html   # Linux
```

Or serve it locally:

```bash
python -m http.server 8000   # then visit http://localhost:8000
```

## What it demonstrates

| Acceptance criterion | Where to look in the page |
| --- | --- |
| **Multi-section layout with Flexbox** | Navbar, hero, feature cards, and footer all use `display: flex`. The feature cards (`.flex-row`) wrap and grow with `flex: 1 1 220px`. |
| **Absolute vs relative positioning** | Section 2. A `position: relative` "stage" anchors `position: absolute` corner badges. The navbar uses `position: sticky`; the hero ribbon is absolutely placed. |
| **Margin, padding & the box model** | Section 3. Nested boxes visualize the four box-model layers (content → padding → border → margin). `box-sizing: border-box` is set globally. |
| **Responsive CSS Grid** | Section 4. The gallery uses `repeat(auto-fit, minmax(180px, 1fr))`; the dashboard uses named `grid-template-areas` that collapse to one column on mobile. |

## Responsiveness

Resize the window (or use device emulation in DevTools) to see:

- Flex rows wrap as space shrinks.
- The grid gallery reflows 4 → 2 → 1 columns automatically.
- The named-area dashboard stacks into a single column under 768px.
- Nav links collapse and buttons go full-width on phones.

## Project structure

```
.
├── index.html    # semantic markup, one section per concept
├── styles.css    # all styling, organized by concept with comments
└── README.md
```

## Built with

Plain HTML5 and CSS3. No frameworks, no JavaScript, no dependencies.
