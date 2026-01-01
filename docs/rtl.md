# RTL Support

Right-to-left support ships in two parts:

1. `rtl-css/style-rtl.css` — loaded on RTL pages after the base stylesheet
2. `demos/digital-agency-rtl/` — a complete RTL demo showing the setup

## Using RTL on any page

Add `dir="rtl"` and `lang="ar"` on the `<html>` element and link the RTL
stylesheet:

```html
<link rel="stylesheet" href="rtl-css/style-rtl.css">
```

The RTL stylesheet flips spacing, text alignment, marquees and the grid
direction without touching the base layout.
