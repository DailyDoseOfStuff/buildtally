# BuildTally

Free home-improvement project calculators — material counts (with waste factor) plus real cost-to-build/hire estimates. Static site, no backend.

## Pages
- `index.html` — hub
- `deck-cost-calculator.html`
- `concrete-calculator.html`
- `paint-calculator.html`
- `roofing-calculator.html`
- `flooring-calculator.html`
- `fence-calculator.html`

## Stack
Plain HTML/CSS/JS. Each calculator is one self-contained file with inline styles, vanilla-JS math, JSON-LD FAQ schema, and SEO meta. Deployed on Cloudflare Pages.

## Monetization
- Material mode → affiliate product links (`rel="sponsored nofollow"` placeholders, swap in real links).
- Cost mode → pay-per-call/lead home-services CTA (swap in network link).
- Display ads (Raptive/Mediavine) once traffic threshold is met.
