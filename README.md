# wear.co — Prints that move.

A single-page, dark-themed e-commerce storefront for **wear.co**, a Karachi-based custom hoodie studio specializing in limited-run, hand-pressed apparel with animated graphic prints.

## Features

- **Hero & Navigation:** Fixed glassmorphic nav bar with a mobile slide-out drawer, live cart counter, animated SVG hoodie preview, cycling live-print badge, and scrolling marquee.
- **Limited-Drop Shop:** Six hoodies (*Nebula Drift*, *Circuit Bloom*, *Glitch Static*, *Liquid Chrome*, *Ash Bloom*, *Void Pulse*) with animated SVG gradient prints, size selectors (`S`–`2XL`), and add-to-cart controls.
- **Interactive "Build Your Own" Configurator:** Real-time SVG preview where customers choose a base color (*Ink Black*, *Stone*, *Moss*, *Blood*), print pattern, and size with dynamic pricing.
- **Custom Request Studio:** Live text-and-color hoodie preview form allowing users to submit custom print ideas, text placement (*Chest*, *Back*, *Sleeve*), and size. Saves locally via `localStorage` and optionally posts to a backend API.
- **Brand Storytelling & Social Proof:** 4-step production process (*Sketch*, *Animate*, *Hand-press*, *Ship*), customer reviews, and a newsletter signup form.
- **Shopping Cart & PayPal Checkout:** Slide-out cart drawer with quantity controls, subtotal calculation, toast notifications, and PayPal SDK integration.

## Quick Start (GitHub Pages)

1. Rename `index.html.html` to **`index.html`** and upload it to the root of a public GitHub repository.
2. Upload this `README.md` alongside it.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, select **Deploy from a branch**, choose **`main`** and **`/ (root)`**, then click **Save**.
5. Your site will be live in 1–2 minutes at `https://<your-username>.github.io/<your-repo-name>/`.

## Configuration (Payments & Backend)

To enable live PayPal checkout and backend custom-request submissions, update the `CONFIG` object inside the `<script>` tag in `index.html`:

```javascript
const CONFIG = {
  API_BASE_URL: '[https://YOUR-BACKEND-URL.vercel.app](https://YOUR-BACKEND-URL.vercel.app)', // No trailing slash
  PAYPAL_CLIENT_ID: 'YOUR_PAYPAL_CLIENT_ID',            // From developer.paypal.com
};
