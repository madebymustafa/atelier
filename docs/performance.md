# Performance

The theme is prebuilt and static, so there is no runtime overhead.

## What is already done

- Vendor scripts are bundled into a single `vendors.js` and minified
- Stylesheets ship in minified form alongside readable sources
- Images use explicit dimensions to avoid layout shift
- Fonts are subset icon fonts rather than heavy webfonts

## When optimizing further

- Preload the hero image on the entry page
- Add `width` and `height` attributes where images are sized in CSS
- Serve `style.min.css` and `vendors.min.js` on the production host
- Enable Brotli or gzip compression at the server
