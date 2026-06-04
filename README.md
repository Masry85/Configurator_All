# Powerline — Website

A modern, fast, fully responsive redesign of the Powerline corporate website.
Powerline is an ABB-certified panel builder and electrification solutions
manufacturer (low & medium voltage) and turnkey electromechanical contractor
based in Cairo, Egypt.

## Highlights

- **Zero build step** — pure HTML, CSS and vanilla JS. Open `index.html` and it works.
- **Responsive** — mobile-first layout with an accessible slide-in mobile menu.
- **Modern design system** — custom CSS variables, gradient brand palette, soft
  shadows, glassmorphism hero card.
- **Motion** — scroll-reveal animations, animated stat counters, scrollspy nav,
  sticky header, back-to-top — all respecting `prefers-reduced-motion`.
- **SEO-ready** — semantic HTML, meta + Open Graph tags, JSON-LD Organization
  schema, canonical URL.
- **Accessible** — skip link, ARIA attributes, keyboard support (Esc closes menu),
  focus-visible styles.
- **Contact form** — works with no backend via a `mailto:` handoff; easy to swap
  for a real endpoint.

## Structure

```
index.html        # Single-page site (hero, services, products, about, sectors,
                  # process, locations, contact, footer)
css/styles.css    # Design system + all components
js/main.js        # Nav, scrollspy, reveal, counters, form, back-to-top
assets/           # favicon.svg
```

## Run locally

No tooling required — just open the file:

```bash
# option A: open directly
open index.html            # macOS  (use xdg-open on Linux)

# option B: serve it (recommended)
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Any static host works — GitHub Pages, Netlify, Vercel, S3/CloudFront, or the
existing web server. For GitHub Pages: push this branch and enable Pages on the
repository root.

## Customizing

- **Brand colors** — edit the CSS variables at the top of `css/styles.css`
  (`--navy-*`, `--blue-500`, `--cyan-400`, `--amber-500`).
- **Content** — all copy lives in `index.html`. Update product cards, stats,
  timeline, locations and contact details inline.
- **Contact form** — to capture submissions server-side, replace the `mailto:`
  handoff in `js/main.js` with a `fetch()` POST to your endpoint (e.g. Formspree,
  Netlify Forms, or a custom API).
- **Real photography** — swap the gradient hero/about visuals for product and
  factory photos when available (use `loading="lazy"`).

## Notes

Company facts (founding year, 2,000+ projects, two factories, ABB/Schneider
partnership, addresses and phone) are sourced from public information about
Powerline. Replace placeholder email (`info@powerline.com.eg`) and the timeline
milestone years with confirmed figures before going live.
