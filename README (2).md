# TechZone Web

A demo electronics storefront in plain HTML, CSS and JavaScript: 35 products across six categories, with search, sorting, saved items and a cart. No frameworks, no build step, nothing to install.

It is the web version of my Flutter app [TechZone](https://github.com/mohamedgamal12600/tech-zone), built as a static site.

## What's in it

- **35 products in 6 categories** — consoles, laptops, smartphones, headphones, tablets and accessories, with prices in EGP and a local image for each one
- **Home page** — hero, shop-by-category tiles and a product grid
- **Search and sorting** — live search by name, category chips, and sort by price (low to high, high to low) or name
- **Product pages** — hash routing (`#/product/12`), quantity picker, add to cart, a link to the brand's site, and four related products
- **Saved items** — a heart on every card, kept in `localStorage`
- **Cart** — a slide-in drawer with quantities and a subtotal, also kept in `localStorage`
- **Small touches** — toast messages when something is added, a fallback tile when an image is missing, and Escape closes the cart

Checkout is a demo: it shows a message saying no payment is taken, because there is no backend.

## How to run it

The app is `index.html`, with the styles in `css/style.css` and the logic in `js/app.js`. `TechZone.html` is the same app with its CSS and JavaScript inlined into one file, for when you want to see everything in one place. Both read their images from `assets/images`.

Open `index.html` in a browser, or serve the folder so the relative paths behave exactly as they would on a host:

```bash
python3 -m http.server 8000
```

then open <http://localhost:8000/>.

## Notes

The only external resource is the Poppins font from Google Fonts. The store design is based on the free "Electronics E-Commerce App UI" by Heba Zatar, as credited in the footer.

More of my work: [github.com/mohamedgamal12600](https://github.com/mohamedgamal12600) · [mohamedgamal12600.github.io](https://mohamedgamal12600.github.io/)
