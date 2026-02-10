# CLAUDE.md

## Project Overview

Static HTML/CSS/JavaScript portfolio website for Kevin Rodricks, hosted on GitHub Pages at `kryptokingjohn.github.io`. No frameworks, build tools, or package managers — just hand-coded HTML, CSS, and vanilla JS served directly by GitHub Pages.

## Repository Structure

```
/
├── index.html          # Main portfolio/CV landing page
├── contactme.html      # Contact form page (mailto-based)
├── hobbies.html        # Hobbies listing page
├── css/
│   └── styles.css      # Main site stylesheet
├── images/             # Background images and profile photo
├── Stopwatch/          # Portfolio project: stopwatch timer app
│   ├── index.html
│   ├── project4.js     # Stopwatch logic (vanilla JS)
│   └── styles.css      # Stopwatch-specific styles
├── LICENSE             # MIT License (2022)
└── README.md
```

## Tech Stack

- **HTML5** — semantic markup, table-based layouts in places
- **CSS3** — vanilla CSS, no preprocessors
- **JavaScript** — vanilla JS, no libraries or frameworks
- **External CDNs**: Google Fonts (Roboto), FontAwesome 6.2.0

## Development Workflow

### No Build Process

There is no build step. Edit files directly and push to deploy.

### Deployment

GitHub Pages auto-deploys from the default branch on push. No CI/CD pipelines or GitHub Actions are configured.

### Local Development

Open any `.html` file directly in a browser, or use a local server:
```bash
python3 -m http.server 8000
```

## Key Conventions

### HTML
- HTML5 doctype with responsive viewport meta tags
- External stylesheet links in `<head>`
- Mix of semantic elements and table-based layout

### CSS
- Global reset: `* { margin: 0; padding: 0; box-sizing: border-box; }`
- Color palette from [ColorHunt](https://colorhunt.co/palette/94b49fcee5d0fcf8e8ecb390): `#94B49F`, `#CEE5D0`, `#FCF8E8`, `#ECB390`
- Hex color codes throughout
- Class-based selectors

### JavaScript
- Vanilla JS with DOM manipulation via `getElementById` / event listeners
- No modules or bundling — scripts loaded via `<script>` tags

## Pages

| File | Purpose |
|------|---------|
| `index.html` | Main portfolio: profile, skills, projects, education, work experience |
| `contactme.html` | Contact form (opens email client via mailto) |
| `hobbies.html` | List of hobbies and interests |
| `Stopwatch/index.html` | Interactive stopwatch timer project |

## Portfolio Projects

1. **Stopwatch** (`/Stopwatch/`) — Implemented. Timer with play/pause/reset using `setInterval`.
2. **Tic Tac Toe** — Listed on index but not yet implemented.
3. **Budget Tool** — Listed on index but not yet implemented.

## Notes for AI Assistants

- No `.gitignore` exists. Avoid committing node_modules, .env files, or OS artifacts.
- Images are large (1.7-6.1 MB). Consider optimization if adding new images.
- The `css/new.new` file is an empty leftover and can be safely deleted.
- Contact form uses `mailto:` — it opens the user's email client, not a server submission.
- Personal contact info (phone, email) is in the HTML. Do not expose or duplicate this data unnecessarily.
- No test suite or linter is configured.
