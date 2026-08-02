# Ruskin 1 Auto Repair — Demo Site

Single-file demo website (`index.html`) built for **Ruskin 1 Auto Repair**, a full-service auto repair shop on U.S. Highway 41 in Ruskin, FL. Part of the Wilson's Websites demo-first sales pitch.

## Business facts
- **Name:** Ruskin 1 Auto Repair
- **Phone:** (813) 296-1983
- **Address:** 405 N U.S. Hwy 41, Ruskin, FL 33570
- **Hours:** Mon–Fri 7:30 AM–5 PM · Sat/Sun closed
- **Google:** 4.4★, 241 reviews
- **Services:** diagnostics, A/C repair, engine & transmission work, brakes, suspension & steering, scheduled maintenance

## Design
Rugged Highway-41 workhorse look — deep army-green and warm charcoal over khaki-cream, with a brass-amber accent. Fonts: **Changa** (display) + **Mulish** (body). Full-bleed shop-bay hero, three alternating garage feature bands (tool wall, engine parts, mechanic at work), real Google reviews, and an hours/location block with an embedded map.

## Build notes / conventions
- `noindex` meta with removal comment (demo only — remove before go-live).
- Absolute Open Graph + Twitter card image (`og:image` = real Unsplash URL).
- `LocalBusiness` / `AutoRepair` JSON-LD with opening hours, address, aggregate rating, and three reviews.
- No contact forms, no invented facts (no email, license, or founding-year claims), no fixed bottom call bar. Sticky header call button stays visible down to 390px; brand name wraps below 560px.
- Overflow guardrails: `overflow-x: clip`, `min-width: 0` on grid/flex children, longhand vertical padding on wrap-style bands.
- Reduced-motion-respecting scroll reveals, lazy-loaded imagery, semantic HTML, alt text, AA contrast. Works from `file://`.
- Images: Unsplash only, topical, verified HTTP 200, viewed for fit, and confirmed globally unique across all sibling sites/templates.
- Footer credit: **Website by Wilson Innovations** → https://wilsoninnovations.net

## Deploy
Live via GitHub Pages at repo `wilsonramstead/ruskin-1-auto-repair`:
https://wilsonramstead.github.io/ruskin-1-auto-repair/
