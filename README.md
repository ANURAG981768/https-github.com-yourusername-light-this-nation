# Light This Nation — by Moksha Global

Next-gen industrial LED storefront. Open `index.html` — no build step.

## Files
- `index.html` — single-page site
- `styles.css` — design tokens, layout, motion
- `app.js` — Kelvin scrubber, catalog, cart, Stripe + quote handoff

## Contact (wired into the site)
- Email: **mokshaglobal.org@gmail.com**
- Phone: **(540) 397-9223**

## Stripe setup

1. Log into your Stripe Dashboard.
2. Go to **Payment Links → New**.
3. Create a Payment Link — it will look like `https://buy.stripe.com/xxxxxxxxxxx`.
4. Paste it into `app.js` → `CONFIG.stripePaymentLink`.

## Product images

To add real product photos:

1. Open the catalog PDF and screenshot/crop each product image.
2. Save them in a `products/` folder (e.g. `products/LTN-FL-100W.webp`).
3. In `app.js`, add an `img` field to each product in the `PRODUCTS` array:
   ```js
   { sku: "LTN-FL-100W", img: "products/LTN-FL-100W.webp", ... }
   ```
4. The catalog cards will automatically use the image instead of the SVG illustration.

## Quote form

Configure `CONFIG.quoteEndpoint` in `app.js` with a [Formspree](https://formspree.io/) endpoint to receive real submissions.

## Hosting

Drag the folder to **Netlify**, **Cloudflare Pages**, or **Vercel**. Free tier is fine.
