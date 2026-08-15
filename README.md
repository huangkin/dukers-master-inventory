# Dukers Master Inventory (published site)

The customer-facing **Dukers Master Inventory** pages, served via GitHub Pages.
Unlisted: the pages carry `noindex` and a deny-all `robots.txt`; customers reach
the report only through the exact URL they are given.

- `site/` — the published static pages (summary + one page per warehouse)
- `refresh.yml` — rebuilds the site from Odoo every 15 minutes (build code is
  checked out read-only from the private `dukers-inventory-recon` repo)
- `static.yml` — deploys the committed `site/` on push (initial publish / manual)
