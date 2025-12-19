# Customization

## Colors

Global color tokens live in `sass/_variables.scss`. Change the brand values
there and recompile:

```scss
$primary-color: #0f63e6;
$heading-color: #17213d;
```

## Typography

Font stacks and type scale are defined in `sass/core/_typography.scss`.
Headline sizes use a fluid scale that steps down on small screens.

## Header variants

Copy the header markup from one of the `header-*.html` pages into any demo
page. The header styles are scoped so swapping variants does not affect
the rest of the layout.

## Per-demo styles

Each demo in `demos/` ships its own stylesheet (for example
`demos/accounting/accounting.css`) loaded after the shared styles.
