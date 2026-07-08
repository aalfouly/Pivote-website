# Analytics — GA4 · Google Tag Manager · Microsoft Clarity

All three are integrated in the page and **guarded**: nothing loads (and no
network requests fire) until you replace the placeholder IDs, so the site stays
clean and error-free until you're ready.

## 1. Add your IDs (one place)

In `Instituto Pivote.dc.html`, near the top, find the `window.__ANALYTICS__`
block and replace the three values:

```js
window.__ANALYTICS__ = {
  GTM_ID: 'GTM-XXXXXXX',     // -> your GTM container, e.g. GTM-abc1234
  GA4_ID: 'G-XXXXXXXXXX',    // -> your GA4 measurement ID, e.g. G-ab12cd34ef
  CLARITY_ID: 'xxxxxxxxxx'   // -> your Clarity project ID, e.g. abcdefghij
};
```

Also replace `GTM-XXXXXXX` in the one `<noscript>` GTM tag near the top of the
page body (the no-JavaScript fallback).

Where to find each ID:
- **GTM:** tagmanager.google.com → your container → `GTM-XXXXXXX` top bar.
- **GA4:** analytics.google.com → Admin → Data streams → your web stream → `G-…`.
- **Clarity:** clarity.microsoft.com → your project → Settings → `Project ID`.

## 2. Avoid double-counting

If you prefer to manage **GA4 inside GTM** (recommended), leave `GA4_ID` as the
placeholder here and add the GA4 Configuration tag in the GTM UI instead —
otherwise GA4 runs both directly and via GTM and counts twice.

## 3. Conversion events (already wired)

The page fires these to GTM `dataLayer`, GA4, and Clarity automatically:

| Event name | Fires when |
|------------|-----------|
| `book_placement_test_click` | any "Book Free Placement Test" button/link is clicked |
| `generate_lead` | the contact form is submitted |
| `phone_click` | the phone number is clicked |
| `email_click` | the email address is clicked |
| `social_click` | an Instagram/Facebook link is clicked (`network` param) |

In GTM, create **Custom Event** triggers matching these names to fire your tags
(e.g. Google Ads / Meta conversion tags). In GA4 they arrive as events you can
mark as **Key events (conversions)** under Admin → Events.

To fire your own event from anywhere: `window.ipTrack('event_name', { label: '…' })`.

## 4. CSP

The Content-Security-Policy (page `<meta>` and all host configs in this repo)
already allows the required domains: `googletagmanager.com`,
`google-analytics.com`, `analytics.google.com`, `clarity.ms`, `c.bing.com`.
