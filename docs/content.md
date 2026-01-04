# Adding Content

## Pages

Copy the page you want to extend (for example `blog-classic.html`), rename
it, and edit the sections. Keep the `demo-` prefix for new demo pages so
the build pipeline picks them up.

## Demos

A new demo needs three things:

1. A folder `demos/<name>/` with `<name>.css`
2. A page `demo-<name>.html` linking that stylesheet
3. Any imagery in `images/` prefixed `demo-<name>-`

## Imagery

Shared imagery lives directly in `images/`. Demo-specific imagery uses the
`demo-<name>-` prefix so it stays grouped.
