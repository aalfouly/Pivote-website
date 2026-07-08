# Deployment Guide — Instituto Pivote

This is a **static site**. Upload the contents of this `production/` folder to
any static host. The entry point is `index.html`.

---

## 0. Pre-flight checklist

- [ ] Replace analytics IDs in `index.html` (`window.__ANALYTICS__` + the
      `GTM-XXXXXXX` in the `<noscript>` tag). See `ANALYTICS.md`.
- [ ] Confirm the domain in `index.html`, `sitemap.xml`, `robots.txt`
      (default: `https://institutopivote.com/`).
- [ ] Confirm phone, email, and social links are correct.
- [ ] Upload **all** files, keeping the folder structure (`image/`, `assets/`).

---

## 1. Choose a host

### A. Apache (cPanel / shared hosting / VPS)
1. Upload everything in `production/` to your web root (e.g. `public_html/`).
2. The included **`.htaccess`** applies HTTPS redirect, security headers,
   caching, MIME types and the custom 404 automatically.
3. Ensure `mod_rewrite`, `mod_headers`, `mod_deflate`, `mod_expires` are on
   (standard on cPanel).

### B. IIS (Windows Server)
1. Copy `production/` into the site folder (e.g. `C:\inetpub\wwwroot\pivote`).
2. The included **`web.config`** sets the default document, HTTPS redirect,
   security headers, caching, MIME types and the custom 404.
3. Install the **URL Rewrite** module if the HTTPS rule doesn't apply.

### C. Netlify / Cloudflare Pages
1. Drag-and-drop the `production/` folder in the dashboard, or connect the repo
   and set the publish directory to `production`.
2. Add a `_headers` file (see project root) for security headers — `.htaccess`
   and `web.config` are ignored on these hosts.
3. HTTPS is automatic.

### D. Vercel
1. Deploy the folder; add `vercel.json` (project root) for headers.
2. HTTPS is automatic.

### E. GitHub Pages
1. Push `production/` contents to the `gh-pages` branch (or `/docs`).
2. Settings → Pages → enable, and **Enforce HTTPS**.
3. GitHub Pages can't set custom headers — put **Cloudflare** in front to add
   security headers, or rely on the in-page CSP `<meta>` (HSTS &
   Permissions-Policy still need a proxy). The 404.html is served automatically.

---

## 2. Domain & DNS

1. Point your domain's `A` / `CNAME` records at the host (per host docs).
2. Redirect `www` → apex (or vice-versa) so it matches the canonical URL.
3. Wait for DNS propagation (minutes to a few hours).

---

## 3. HTTPS / TLS

- Managed hosts (Netlify, Vercel, Cloudflare, most cPanel) provision and renew
  certificates automatically.
- Self-managed Apache/Nginx: use **Let's Encrypt** via `certbot`, auto-renew
  with a cron job.
- All included configs redirect HTTP → HTTPS and send **HSTS**. Once stable,
  optionally submit the domain at https://hstspreload.org.

---

## 4. Post-deployment verification

- [ ] Site loads over `https://` and HTTP redirects to HTTPS.
- [ ] Visit a bad URL → branded **404.html** shows.
- [ ] Test on mobile + desktop; open the hamburger menu under 900px.
- [ ] Submit the contact form → success ("¡Gracias!") message appears.
- [ ] Both branch maps render in the contact section.
- [ ] Headers grade **A** at https://securityheaders.com
- [ ] TLS grade **A** at https://www.ssllabs.com/ssltest/
- [ ] Rich results valid at https://search.google.com/test/rich-results
- [ ] Realtime hits appear in GA4 / Clarity after replacing analytics IDs.
- [ ] Submit `sitemap.xml` in Google Search Console.

---

## 5. Notes

- The page renders client-side via `support.js`; keep it alongside `index.html`.
- All asset paths are **relative**, so the site works in a subfolder too
  (e.g. `example.com/pivote/`) — but update absolute URLs in `sitemap.xml`,
  `robots.txt` and the Open Graph tags to the full public path.
