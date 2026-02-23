# CLAUDE.md — Coding Dojo

This file documents the codebase structure, conventions, and development workflow for AI assistants working on this repository.

## Project Overview

**Coding Dojo** is a static-HTML team activity portal for running 90-minute creative coding sessions. Participants complete short 10–15 minute mini-project sprints followed by optional show-and-tell rounds. The site provides the event guide and pre-built challenge activities.

- **Audience:** Developers at a team event (2–12 people, all skill levels)
- **Hosting:** Any static file server or direct browser open — no backend required
- **No build step, no package manager, no server runtime**

---

## Repository Structure

```
coding-dojo/
├── CLAUDE.md                          # This file
├── README.md                          # Minimal repo description
├── index.html                         # Main landing/event guide page
└── activities/
    └── worst-ui-challenge.html        # "Bad UI Battles" challenge activity
```

### File Purposes

| File | Purpose |
|------|---------|
| `index.html` | Main event landing page: overview, schedule, 14+ challenge ideas, setup checklist |
| `activities/worst-ui-challenge.html` | Self-contained challenge page for the "Bad UI Battles" activity |
| `README.md` | Placeholder repo title only — not a user-facing document |

---

## Tech Stack

- **HTML5** — semantic markup, no templating engine
- **CSS3** — custom properties (variables) for theming, no preprocessor
- **JavaScript** — vanilla ES6+, no frameworks, all inline within `<script>` tags
- **Bootstrap 5.3.2** — loaded via CDN for responsive grid and components
- **Font Awesome 6.5.1** — loaded via CDN for icons

All external dependencies are CDN-loaded. There is no `package.json`, `node_modules`, or any local dependency installation required.

---

## Development Workflow

### Running the Site

Open any HTML file directly in a browser, or serve with any static server:

```bash
# Python (simplest)
python3 -m http.server 8000

# Node.js (if available)
npx serve .
```

No build step, compilation, or environment setup is needed.

### Adding a New Activity

1. Create a new HTML file under `activities/` (e.g., `activities/my-challenge.html`)
2. Use the existing `worst-ui-challenge.html` as a structural template
3. Include the back-navigation link in the navbar:
   ```html
   <a class="navbar-brand fw-bold" href="../index.html">
       <i class="fas fa-arrow-left me-2"></i>Back to Coding Dojo
   </a>
   ```
4. Link the new activity from `index.html` in the "Ideas" section (see the `#problems` section)

### Making Changes to the Main Page

- Challenge idea cards are inside `<div class="col-md-6 mb-4">` blocks within `#problems`
- The schedule/how-it-works content is in the `<div class="container">` block after `#overview`
- The setup checklist items are `<div class="form-check">` elements inside `#setup`

---

## Code Conventions

### HTML

- Semantic HTML5 elements (`<nav>`, `<section>`, `<footer>`)
- All pages include proper `<meta charset="UTF-8">` and viewport meta tags
- Bootstrap grid (`container` > `row` > `col-*`) for all layouts
- Section anchors use `id` attributes for smooth-scroll navigation

### CSS

CSS custom properties (variables) are defined in `:root` and must be used for brand colors:

**`index.html` color scheme (indigo/purple):**
```css
--primary-color: #6366F1;
--secondary-color: #8B5CF6;
--accent-color: #EC4899;
--dark-bg: #1F2937;
--light-bg: #F3F4F6;
```

**`activities/worst-ui-challenge.html` color scheme (red/amber — intentional warning feel):**
```css
--primary-color: #DC2626;
--secondary-color: #F59E0B;
--accent-color: #8B5CF6;
--dark-bg: #1F2937;
--light-bg: #F3F4F6;
```

New activity pages should define their own color scheme via CSS variables to give each challenge a distinct visual identity.

**Reusable CSS classes defined across pages:**
- `.content-card` — white card with border-radius and shadow
- `.hero-section` — gradient banner at the top of the page
- `.tip-bubble` / `.idea-bubble` — highlighted callout boxes
- `.problem-card` — left-bordered idea card in the challenge list

### JavaScript

- Vanilla JavaScript only — no jQuery, React, Vue, or other libraries
- All scripts are inline `<script>` blocks at the bottom of `<body>`
- Use `document.querySelector` / `querySelectorAll` for DOM selection
- Use `addEventListener` for all event binding (no inline `onclick=` handlers on non-interactive-demo elements)
- The `worst-ui-challenge.html` file intentionally contains anti-pattern JavaScript (random behavior, intercepted events, moving elements) as part of the bad-UX educational demo — this is expected and correct

### Navigation

- The main navbar uses Bootstrap's `navbar-expand-lg` collapse pattern
- Smooth scroll is implemented via JavaScript on `<a href="#anchor">` links
- Activity pages link back to `../index.html` via the navbar brand

---

## Key Interactions & JavaScript Behavior

### `index.html`

- **Checkbox strikethrough:** Checking setup-checklist items applies `opacity: 0.6` and `text-decoration: line-through` to the parent label
- **Smooth scroll:** All `href="#anchor"` links use `scrollIntoView({ behavior: 'smooth' })`

### `activities/worst-ui-challenge.html`

The following behaviors are **intentional** (part of the "bad UI" joke):

| Element | Behavior |
|---------|----------|
| Phone number field | `<input type="range">` displayed upside-down via CSS |
| Password field | Displays typed password in plain text below the field |
| Password font | Changes to a random font on every keystroke |
| Name field | Limited to 3 characters max |
| "Terms" checkbox | 5px × 5px; randomly resizes and rejects clicks |
| Submit button | Translates 150px right and 30px up on hover |
| Annoying tooltip | Fixed-position element that follows the mouse cursor randomly (~5% chance per 100ms interval) |
| Form submission | Shows a random error/success message; 50% chance of resetting the form afterward |
| Name placeholder | Cycles through nonsense placeholder strings every 2 seconds |
| Email validation | Requires exactly 5 vowels via regex `pattern` attribute |

Do not "fix" these behaviors — they are the point of the activity.

---

## No Tests, No CI/CD

There is no test infrastructure, linter, formatter, or CI pipeline. Code quality is maintained manually. When making changes:

- Validate HTML structure visually in a browser
- Test responsive layout at mobile and desktop widths (Bootstrap breakpoints: `sm` 576px, `md` 768px, `lg` 992px)
- Check that CDN resources load (requires an internet connection)

---

## Git Workflow

The repository uses a simple branch-based workflow:

- **`main`** — stable/production branch
- Feature branches follow the pattern: `claude/<description>-<id>`

Commit messages should be short and descriptive (imperative mood, e.g. `add emoji-translator activity page`).
