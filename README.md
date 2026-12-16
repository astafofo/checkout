# checkout — Atelier No. 8 fictional wardrobe

**Planned demo URL:** `https://astafofo.github.io/checkout/` (planned; not published)

A fictional luxury-fashion storefront presented as an editorial collection, not a real shop.

## Features
- Twelve individually illustrated products across clothing and useful objects, with image-led, offset layout.
- Product detail view with size and color selections; search, collection filters, and sort order.
- Wishlist and quantity-aware shopping bag saved locally in the browser.
- Demo order summary showing item count and total without requesting an address, personal information, or payment.
- Responsive product gallery, slide-in bag, and restrained image transitions.

## Technology
Vanilla HTML, CSS and JavaScript with original SVG product illustrations. No framework, package manager or commerce API. Cormorant Garamond and Manrope are optional Google Fonts.

## Use and local setup
Open `index.html` in a current browser. Browse or filter products, open a piece to choose options, and add it to the bag. Bag and wishlist state use local browser storage and can be cleared through the browser's site-data controls. The checkout action only shows a local demo summary.

## Limitations
This is a fictional design demo: product names, images and prices are invented. It does not sell, fulfill or reserve products, and it has no user accounts, shipping, taxes, backend, payment flow or personal-data collection. Persistence is limited to this browser profile; storage may be unavailable in private or restricted contexts.

## Assets and licensing
All twelve fashion and object illustrations and the favicon are original SVG artwork in `assets/`. Google Fonts retain their respective open font licenses. Project source is MIT licensed; see `LICENSE`.
