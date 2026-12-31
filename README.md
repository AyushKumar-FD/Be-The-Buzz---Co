# Be the Buzz — Services Page Clone

A frontend clone of the **Be the Buzz** Services experience, built to practice editorial typography, layered entrance reveals, responsive multi-column card layouts, and stateful UI transitions.

## Overview
This project recreates the visual hierarchy and interactive service breakdown from **Be the Buzz**, pairing a full-viewport hero and clipped display heading with a value-proposition intro band and an interactive services section covering:
- **Account-Based Revenue Architecture**
- **RevOps & Tech Stack Architecture**
- **Full-Funnel Revenue Ownership**

## Key Features
- **Entrance & Overlay Choreography:** Full-bleed reveal overlay transitioning into staggered `.animate-up` states for the navigation bar, hero artwork, and bottom `SERVICES` lockup.
- **Clipped Typography & Visual Depth:** Large-scale display lettering using `background-clip: text` over a mask texture, paired with a subtle tinted background layer in the services section.
- **Interactive Card State Machine:** Vanilla JS state transitions (`funnel`, `account`, `revops`) with `requestAnimationFrame` column `flex-grow` morphing, card reordering, height FLIP animations, and `busy` guards to prevent overlapping clicks.
- **Content & Accessibility Sync:** Collapsible `.p2-card-body` panels coordinated with `aria-expanded`, `aria-label`, and `+` / `−` trigger indicators.

## Tech Stack
- **Markup:** Semantic HTML5
- **Styling:** CSS3 (Flexbox, `clamp()`, custom cubic-bezier transitions, `@font-face` WOFF2 declarations)
- **Scripting:** Vanilla JavaScript (ES Modules, DOM & ARIA state management)
- **Tooling / Environment:** Vite / ES-module local dev server (with GSAP / ScrollTrigger experiments explored during development)

## Project Structure
```text
be-the-buzz-main/
├── index.html
├── src/
│   ├── style.css
│   └── main.js
├── public/ # or root assets depending on your setup
│   ├── bethebuzz-logo-dark.svg
│   ├── hero.png
│   ├── mask.jpg
│   └── *.woff2
└── package.json
