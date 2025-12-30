# Accessibility

Atelier is built with semantic HTML5 and passes automated checks with
standard tooling.

## Baseline

- All pages use a single `h1`, sectioned headings and landmark regions
- Buttons and links are labelled; icon-only controls carry `aria-label`
- Modals trap focus and return it on close
- Form fields ship with `label` elements and visible focus styles
- `prefers-reduced-motion` disables decorative animation
- Focus-visible outlines are styled, not removed

## Recommended

Run each page through a contrast check before replacing the brand colors,
and add `alt` text to any imagery you swap in.
