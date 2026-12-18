# Virlago

Demo storefront for Virlago streetwear, hosted on GitHub Pages:
**https://maskedocho.github.io/virlago/**

A single-page shop in plain HTML, CSS and JavaScript: no build step and no framework.

- **Closet-rail hero:** real product photos hang side-on and turn to face you on hover (tap on phones).
- **Shop:** categories, search, filters, product pages with galleries, sizes and stock.
- **Bag:** saved in the browser.
- **Demo checkout:** details, then shipping, payment and confirmation, ready to connect to Stripe.

> Prices, stock, policies and product names are sample settings. The checkout runs in **demo mode**: it asks for no card details and takes no payment.

## Files

```
index.html        the whole site (markup, styles, script)
img/              product photography (studio, flat-lay, close-ups)
img/rail/         hero rail: backdrop plus front and side cutouts per piece
.nojekyll         serve files as-is on GitHub Pages
```

## Checkout and Stripe

The full walkthrough is built into the site at **`#stripe-setup`**:
https://maskedocho.github.io/virlago/#stripe-setup

Short version:

1. Create a Stripe account and stay in **test mode**.
2. Add the products and prices in the Stripe Dashboard.
3. **Option A: Payment Links (no server).** Create a test-mode Payment Link and set *After payment → Redirect* to `https://maskedocho.github.io/virlago/#order-success`. Then edit the config near the checkout code in `index.html`:

   ```js
   const STRIPE = { mode: 'test', paymentLink: 'https://buy.stripe.com/test_…' };
   ```

   The payment step then opens Stripe Checkout. A Payment Link sells one product, so use option B for a mixed bag.
4. **Option B: Checkout Sessions (full bag).** Add a small serverless function (Cloudflare Workers, Netlify or Vercel) that creates a Checkout Session from the bag and returns `session.url`.
5. Listen for the `checkout.session.completed` webhook to save the order and send emails.
6. Test with card `4242 4242 4242 4242` (succeeds) and `4000 0000 0000 0002` (declined), using any future date and any CVC.

**Never commit the Stripe secret key (`sk_…`).** GitHub Pages is public. The secret key lives only in the server function's environment variables.

## Updating the site

Edit `index.html` or the images, then commit and push to `main`. GitHub Pages redeploys in about a minute.
