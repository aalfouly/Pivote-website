# assets/icons/

Every icon used across the website, exported as an individual, self-contained
SVG file (24×24 viewBox, 2px stroke — Lucide-based, matching the original design
exactly). Brand marks (Instagram, Facebook) are included as clean SVGs.

## How they're used

Icons are referenced from the HTML/CSS via CSS `mask` so a **single file per
icon** can be rendered in any color (it inherits the element's text color via
`background-color: currentColor`, exactly like the original inline icons):

```html
<span aria-hidden="true" style="
  display:inline-block; width:18px; height:18px;
  background-color: currentColor;                 /* or a fixed hex */
  -webkit-mask: url(assets/icons/arrow-right.svg) center/contain no-repeat;
          mask: url(assets/icons/arrow-right.svg) center/contain no-repeat;">
</span>
```

No icons remain embedded inline in the HTML, and there are no duplicate icons.
Paths are relative (`assets/icons/…`), so they work identically on GitHub Pages,
Vercel, Netlify, Apache and IIS.

## Files (18)

| File | Used for |
|------|----------|
| `arrow-right.svg` | CTA buttons, "explore programs", program cards, form submit |
| `arrow-up-right.svg` | Gallery "Follow" link |
| `menu.svg` / `x.svg` | Mobile nav toggle (open / close) |
| `phone.svg` | Hero "Contact Us", contact phone row |
| `mail.svg` | Contact email row |
| `map-pin.svg` | Alexandria & Giza branch rows |
| `clock.svg` | Program duration badge, working-hours row |
| `graduation-cap.svg` | Hero floating "Native-level fluency" badge |
| `check.svg` | Contact form success state |
| `user-round-check.svg` | Why-choose-us: Experienced instructors |
| `messages-square.svg` | Why-choose-us: Interactive classes |
| `calendar-clock.svg` | Why-choose-us: Flexible schedules |
| `monitor-smartphone.svg` | Why-choose-us: Online & offline |
| `users-round.svg` | Why-choose-us: Small groups |
| `badge-percent.svg` | Why-choose-us: Affordable pricing |
| `instagram.svg` | Footer social |
| `facebook.svg` | Footer social |
