# SanjhVerse

[![SanjhVerse portfolio: my name at the centre of a solar system of skill planets over a dusk starfield](assets/screenshot.jpg)](https://sanjhverse-portfolio.netlify.app/)

The personal portfolio of **Sanjh Raj**, Software Engineer in Bengaluru, built as its own little universe.

**Live site:** [sanjhverse-portfolio.netlify.app](https://sanjhverse-portfolio.netlify.app/)

"Sanjh" means dusk, so the whole site is a dusk-to-night sky you fly through. Every section is a region of space with its own nebula colour, and every click and swipe leaves a different mark.

## Features

- **Live starfield** drawn on Canvas, with parallax that follows the pointer, star streaks when you scroll, and a warp jump when you navigate between sections
- **Skill solar system**: skill groups orbit the name as planets; select one to see its skills
- **Seven click effects** (sparks, shockwave, shooting stars, constellation, ringed planet, spiral, embers) that never repeat back to back, plus shooting stars on swipe
- **Swipeable project carousel** with filters, 3D tilt and a glow that follows the pointer
- **Skill constellations** chart, drawn in SVG
- **Ctrl/⌘ K navigator** to jump to any section or run quick actions
- **Contact form** using Netlify Forms, with a spam honeypot and a ready-to-send email fallback
- **Accessible:** keyboard support throughout, ARIA labels, and all animation off when the device asks for reduced motion

## Tech

HTML5 · CSS3 · JavaScript (ES6+) · Canvas 2D API · SVG · IntersectionObserver · ResizeObserver · Pointer Events · Netlify

No framework, build step or dependencies: everything lives in `index.html`.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8000
```

The contact form only sends on Netlify; locally it falls back to opening an email.

## Deploy

Netlify serves the repository root as-is (see `netlify.toml`). Pushing to `main` deploys automatically.

The earlier React + TypeScript version of the portfolio is kept on the `v1-react` branch.

## Contact

[sanjhraj7@gmail.com](mailto:sanjhraj7@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sanjh-raj) · [GitHub](https://github.com/sanjh1234)
