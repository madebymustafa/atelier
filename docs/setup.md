# Setup

Atelier is a plain static site; there is no framework runtime to install to run it.

## Quick start

1. Open `index.html` in a browser, or
2. Serve the `html/` directory with any static file server:

```bash
cd html
python3 -m http.server 8080
```

## With the build pipeline

The optional Gulp pipeline compiles the SCSS partials in `sass/` into the
prebuilt stylesheets in `css/`.

```bash
npm install
npm start        # dev server with BrowserSync
npm run build    # one-shot production build
```

The compiled output is committed, so the site works without any build step.
