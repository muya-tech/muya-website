# Muya Technology website

This repository contains the source for the Muya Technology PLC website at [muyatechnology.com](https://muyatechnology.com/). Production is served by GitHub Pages from the root of the `gh-pages` branch. The `main` branch contains the site builder and committed static output in `dist/`.

## Run locally

```sh
python3 -m http.server 4173 --directory dist
```

Open http://localhost:4173. The site has no runtime dependencies.

## Edit and build

- Edit page content in `build.py`, then run `python3 build.py` to regenerate the HTML pages and original SVG artwork.
- Edit styling and interaction in `dist/style.css` and `dist/app.js`.
- Built HTML and assets are committed to `dist/`.
- Navigation, service tabs, values carousel, spatial gallery, native dialogs, and a local project-brief download are implemented.
- Motion can be paused and respects the operating-system reduced-motion setting.
- The contact-page link opens Muya’s existing inquiry form. The project-brief download creates a file locally and does not submit an inquiry.

- The Products page copy and card content are maintained in `products-page.html`; its optimized captures are in `dist/assets/products/`.

## Publish
GitHub Pages publishes the contents of the `gh-pages` branch root. After building, copy the contents of `dist/` to that branch root, retain its existing `CNAME` file, then commit and push the updated branch. The `vercel.json` configuration is retained for an optional Vercel preview; it does not control the production domain.

## Content and imagery

Published company facts are based on Muya Technology’s website. The contextual photographs depict Addis Ababa; the five team portraits are the images previously published on Muya’s About page. See `ASSETS.md` and the in-site credits for sources and asset details.
