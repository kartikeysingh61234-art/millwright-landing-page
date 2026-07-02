# Millwright — Product Landing Page

A responsive product landing page for a fictional hand-crank coffee grinder brand, built with vanilla HTML, CSS, and JavaScript — no frameworks, no libraries. Built to practice layout, responsive design, and DOM interactivity from scratch.

This is an original design (fake brand, original copy and layout) built in the style of typical product landing pages, rather than a copy of any real, existing website.

**[Live demo →](https://YOUR-USERNAME.github.io/millwright-landing-page/)**
*(link goes live once GitHub Pages is enabled — see Setup below)*

## Features

- Fully responsive layout (mobile nav, fluid grids, no framework)
- Custom draggable SVG dial control — supports mouse, touch, and keyboard (arrow keys), built with pointer events and trigonometry to map cursor position to angle
- Client-side form validation (name, email format, quantity range) with inline error states
- Dynamic pricing toggle that swaps price and feature list via JS
- Accessible FAQ accordion
- Scroll-triggered reveal animations using `IntersectionObserver`
- Respects `prefers-reduced-motion`

## Tech stack

- HTML5
- CSS3 (custom properties, CSS Grid, Flexbox, no framework)
- Vanilla JavaScript (no libraries — DOM APIs, Pointer Events, IntersectionObserver)
- Google Fonts (Fraunces, Work Sans, Space Mono)

## What I'd add next

- Persist form submissions to a real backend or a service like Formspree
- Add unit tests for the validation logic
- Improve Lighthouse accessibility/performance score
- Dark mode toggle

## What I learned

*(fill this in with your own reflection — e.g. working with SVG coordinate math, pointer events, IntersectionObserver, responsive CSS Grid, etc.)*

## Running locally

No build step required. Clone the repo and open `index.html` directly in a browser, or serve it locally:

```bash
git clone https://github.com/YOUR-USERNAME/millwright-landing-page.git
cd millwright-landing-page
python3 -m http.server 8000
# visit http://localhost:8000
```
