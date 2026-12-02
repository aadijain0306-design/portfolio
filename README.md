# JARVIS Portfolio Interface

A responsive, single-page personal portfolio styled as a futuristic JARVIS/HUD interface. It presents an engineer profile, skills, projects, contact details, and animated system-style UI elements.

## Preview

Open `jarvis-portfolio (1).html` directly in a modern browser.

## Features

- Animated boot sequence and system status bar
- Responsive Hero, About, Skills, Projects, and Contact sections
- Interactive custom cursor and smooth navigation
- Animated hexagonal canvas background
- Arc-reactor SVG animation
- Scroll-triggered reveal effects and animated skill bars
- Live clock and dynamic copyright year
- HUD-inspired panels, scan lines, and neon visual effects
- No build tools or package dependencies required

## Running the Portfolio

No installation is required.

### Option 1: Open directly

Open `jarvis-portfolio (1).html` in Chrome, Edge, Firefox, or another modern browser.

### Option 2: Use a local server

From the portfolio directory, run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000/jarvis-portfolio%20(1).html`.

## Customization

The HTML, CSS, and JavaScript are contained in one file. Update the following sections to personalize the portfolio:

- `<title>` and `<div class="hero-name">` for the page and identity
- `#about` for the biography and profile information
- `#skills` for capability categories and percentages
- `#projects` for the selected projects
- `#contact` for email, GitHub, LinkedIn, and availability
- CSS variables at the top of the file to change the color palette

Google Fonts are loaded remotely, so an internet connection is needed to display the configured typography.

## Contact Form

The contact form is currently a visual interface only. It does not send or store submissions. Connect it to a form service or backend before publishing if you need working message delivery.

## Browser Support

Use a current browser with support for CSS Grid, Flexbox, Canvas, and `IntersectionObserver`.
