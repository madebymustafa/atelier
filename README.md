# Atelier

Large static HTML5 site with 62 industry demos and a broad component library.

## Overview

A static HTML5 site comprising over 500 hand-authored pages: 62 industry demos (accounting, architecture, restaurant, real estate, medical, fitness, agency, and store verticals, among others), portfolio and blog systems with multiple layout styles, page headers, modals, and a library of standalone elements (carousels, counters, testimonials, pricing tables, parallax effects, and more). The source is organized as SCSS partials compiled by a Gulp pipeline, with RTL stylesheets, email newsletter pages, and a Revolution Slider integration included.

## Tech Stack

- HTML5
- SCSS (Sass)
- JavaScript (jQuery, GSAP, Swiper, Isotope, and other vendor libraries)
- Gulp 4 build pipeline
- BrowserSync live reload
- Bootstrap 5

## Features

- 62 industry demo sites, plus RTL and responsive refinements, each with multiple inner pages
- Blog system: standard, grid, masonry, metro, and post-type variants (audio, video, gallery, slider, quote)
- Portfolio system: boxed, classic, clean, creative, elegant, and transform layouts with masonry and metro options
- Single-project pages in five styles
- 40+ element pages: carousels, counters, pricing tables, process steps, team, testimonials, marquees, tilt and parallax effects
- 20+ header variants and page-title styles
- Modals (contact, subscription, video, map) and email newsletter pages
- RTL variants and full RTL stylesheets
- Contact and newsletter forms with PHP mailer backends
- Revolution Slider integration

## Getting Started

```bash
npm install
npm start
```

`npm start` runs the Gulp dev server with BrowserSync. One-shot production build:

```bash
npm run build
```

The prebuilt static site lives in the same directory and can be served directly without a build step.

## Project Structure

```
html/
├── sass/                # SCSS partials (core, elements, layouts, shop, vendors)
├── js/                  # main.js, vendors.js, per-feature scripts
├── css/                 # Compiled stylesheets
├── fonts/
├── images/
├── video/
├── revolution/          # Revolution Slider assets
├── rtl-css/             # RTL stylesheets
├── email-templates/
├── demos/               # 62 industry demo sites
├── index.html           # Entry page
└── gulpfile.js
```

## License

© 2025–2026 Mustafa. All rights reserved.