# Deploying

Atelier is static HTML, so any static host works.

## Netlify or Vercel

Point the build command at the `html/` directory:

- Build command: (none)
- Publish directory: `html`

## GitHub Pages

Push the repository and serve the `html/` folder, or copy the contents of
`html/` to the root of a `gh-pages` branch.

## Shared hosting

Upload the contents of `html/` to the document root. The PHP forms in
`email-templates/` require a PHP runtime, everything else is plain files.
