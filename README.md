# Changemakers for Resilient Communities

Website for the RAP Erasmus+ project (KA220-ADU), served at https://www.ruralchangemakers.eu.

Static site, no build step. Cloudflare Pages publishes the repository root on every push to `main`.

- `index.html`: the page, in English, Polish, Bulgarian and Ukrainian (switching runs in the page itself)
- `img/`: photos, illustrations and logos
- `fonts/`: Alegreya and Golos Text, self-hosted (no requests to Google)
- `_headers`: Cloudflare Pages settings
- `404.html`, `robots.txt`, `sitemap.xml`, favicons

Search engines: blocked for now (noindex in index.html, robots.txt and _headers).
