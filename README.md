# Instituto Pivote — Landing Page

Premium, conversion-focused landing page for **Instituto Pivote**, a Spanish
language institute in Egypt (branches in Alexandria & Giza). Built as a fast,
responsive, SEO- and analytics-ready static site.

## What's in this folder (production build)

```
production/
├── index.html            # The landing page (entry point)
├── support.js            # Runtime required by index.html
├── 404.html              # Branded not-found page
├── image/                # Optimized WebP photography + logos, og-cover.jpg
├── assets/               # Favicons (32 / 180 / 512)
├── site.webmanifest      # PWA / installable metadata
├── robots.txt            # Crawler directives + sitemap pointer
├── sitemap.xml           # XML sitemap
├── .htaccess             # Apache config (HTTPS, headers, caching, 404)
├── web.config            # IIS config (HTTPS, headers, caching, 404)
├── README.md             # This file
└── DEPLOYMENT.md         # Step-by-step deployment guide
```

## Features

- **Sections:** sticky nav, hero, about, why-choose-us, programs, gallery,
  contact (with form + branch maps), final CTA, footer.
- **Responsive & mobile-first**, with a JS hamburger menu under 900px.
- **Performance:** WebP imagery (~90% smaller than source), lazy loading,
  trimmed web fonts, minified CSS, deferred icons.
- **SEO:** meta title/description/keywords, canonical, Open Graph, Twitter
  cards, JSON-LD structured data (LanguageSchool + Courses), sitemap, robots.
- **Analytics:** Google Analytics 4, Google Tag Manager, Microsoft Clarity —
  pre-wired with conversion events. See `DEPLOYMENT.md` / `ANALYTICS.md`.
- **Security:** CSP, HSTS, Referrer-Policy, Permissions-Policy, frame &
  content-type protections (via `.htaccess` / `web.config` / host headers).
- **Accessibility:** semantic headings, alt text, focus states, ARIA on nav,
  `prefers-reduced-motion` support, WCAG-AA contrast.

## Before you go live — replace placeholders

1. **Analytics IDs** in `index.html` (`window.__ANALYTICS__`): `GTM_ID`,
   `GA4_ID`, `CLARITY_ID`, and the `GTM-XXXXXXX` in the `<noscript>` tag.
2. **Domain**: the canonical URL, Open Graph URLs, sitemap and structured data
   use `https://institutopivote.com/`. Find-and-replace if your domain differs.
3. **Contact details** are set to: phone `+20 10 11134542`,
   email `info@institutopivote.com`, Instagram `@pivote.instituto`,
   Facebook `Pivote.Instituto` — update if needed.

## Run locally

Any static file server works (needed so `support.js` loads over HTTP, not
`file://`):

```bash
cd production
python3 -m http.server 8080
# open http://localhost:8080
```

## License / credits

Design & build for Instituto Pivote. Created and designed by Scopex.
