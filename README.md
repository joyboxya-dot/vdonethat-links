# vdonethat-links

Shop Finds page for **@vdonethat** — every product from our shorts in one place.
Enter the number you saw in a short (for example `#1`) or search by keyword.

Live: https://joyboxya-dot.github.io/vdonethat-links/

- `index.html` — single-file page (no build step; the only external script is the Google tag `G-FV0WCYQ48Y` in `<head>`).
- Product links are Amazon Associates links (`tag=noforcelab-20`). Prices and availability on Amazon may change.

## Analytics

- GA4 web stream `G-FV0WCYQ48Y` (same NoForceLab property; page path `/vdonethat-links/` keeps it apart from the funnel).
- Event `vdonethat_click` on every "Check on Amazon" click: `item_id` (`#1` ~ `#7`), `product_title`, `page_hash` (`location.hash` at click time), `destination` (`amazon`).
- The click handler does not prevent default, so the Amazon link opens exactly as before; `#1` ~ `#7` deep links work the same way.
