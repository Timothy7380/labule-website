# Lábúlé restaurant website

One-page site for Lábúlé, a Nigerian restaurant in Lagos. Plain HTML, CSS and JavaScript, with no build step.

Live: https://timothy7380.github.io/labule-website/

## Editing

- Everything is in `index.html`; photos and logos are in `img/`.
- Menu and prices: the `M` object in the script, written as `Name|Mainland price|Lekki price`. Leave a price empty if that branch does not sell the dish.
- Outlets and phone numbers: the `outs` array. Event enquiries go to `EV`.

## Run locally

    python3 -m http.server 8000

Every push to `main` updates the live site.
