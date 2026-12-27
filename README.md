# NAYAF public-site static preview (Cloudflare Pages source only)

- Entrypoint: `index.html`; route directories at the root (e.g. `about/index.html`) are directly servable as `/about/`, `/categories/`, etc. `404.html` is the Cloudflare Pages not-found page.
- Supplied NAYAF wordmark is copied as `nayaf-logo.png` for the Persian preview shell. Stitch exports copied to `screens/` as read-only design inputs; their originals under `output/stitch_api_export_20261228/screens/` were not modified.
- Paired desktop/mobile screens switch at 760px in the wrapper. See `ROUTE_MAP.json` for exact design-to-route mapping.
- Public pages included: Home, About, Categories, Industries, Industrial, Medical, Chemical, Electronics, How it Works, Insights, Article listing, Article, FAQ, Contact, Privacy, Terms and 404.
- Persian wrapper navigation; embedded original Stitch screens remain English because no verified translation was supplied. Public preview is not a production service or sourcing result.
- This is a design preview, not an operational site. There is no login/authentication screen. Contact is direct email/WhatsApp only; no forms or customer details are collected. Contact details shown are the user-confirmed business email and WhatsApp only. Online request route and source screens are removed; contact mock forms and all remaining input controls are removed or disabled.
- Current page source uses Stitch's Tailwind CDN script; fonts reference Google Fonts. No extra libraries, backend, API credentials or deployment are added.
- Security/privacy: no collected personal data, secrets, credentials, customer records or database. Admin and customer portal screens are excluded.
- Cloudflare deployment, DNS and worker configuration are not included; keep this directory separate from the existing Telegram worker.

- Contact: nayaff.store@gmail.com and WhatsApp +98 916 030 4175 (user-confirmed). No unverified address or office hours are published.
- GitHub Pages ignores Cloudflare `_headers`; preview HTML includes a CSP meta policy where supported. GitHub Pages response-header controls are not configured here.

- `_headers` sets CSP and security headers. Scripts require inline script allowance for the local resize bridge and the source Tailwind CDN; visual styling/fonts depend on Tailwind CDN and Google Fonts. This is still a labeled preview and should not be treated as an operational/production request portal.
