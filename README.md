# Al-Hassan Desi Honey

Premium e-commerce website for Al-Hassan Desi Honey, a Pakistani honey brand.
"Nature's Sweetness, Directly from Our Land."

## What's in this repo

- `index.html` — the complete website (single self-contained file): homepage, 250g and 500g product pages, working cart, validated checkout form, and WhatsApp checkout.

## View the site

Enable GitHub Pages: repo Settings → Pages → Deploy from a branch → Branch: `main`, Folder: `/ (root)`. The site will be live at `https://muhammadsaad16202-hub.github.io/al-hassan/`.

## Update the store

All store settings live in one `CONFIG` block marked `SITE SETTINGS` at the top of `index.html`:

- `whatsappNumber` — WhatsApp number for orders (international format, no `+`)
- Prices — currently sample prices (250g Rs. 850, 500g Rs. 1,550), labelled "Sample price" on the site
- Delivery / cash-on-delivery wording

## Orders

Orders go through WhatsApp checkout (no backend). The cart is kept for the current visit only. Online payments would need a backend or payment gateway added later.
