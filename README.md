# Sparklingwill Website

Source for [sparklingwill.com](https://sparklingwill.com) — a bilingual
(EN/中文) showcase for **Photo Gotcha**, our AI photo app: upload 1–2
photos, pick a style, pull the crank, get a painted polaroid moment.
(App source: `../photo`.)

## Mission
"Curate the beauty of simplicity."

## Stack
- [Vite](https://vitejs.dev/) (Vanilla JS + CSS), no runtime dependencies.
- `src/paint-engine.js` — canvas loop that "paints" the hero polaroid
  from its dominant colors.
- `src/i18n.js` — EN/中文 strings + toggle.
- Deploys to GitHub Pages via `.github/workflows/deploy.yml` on push to main.

## Local development
1. `npm install`
2. `npm run dev`
3. `npm test` — i18n key parity + paint-engine unit tests.

## Entry URLs
- `/` — the homepage; the full showcase, for anyone who wants to read.
- `/get` — for ad clicks: redirects straight to the device's store (App
  Store on iOS, Play on Android, home otherwise). Never indexed.
- `/download/` — the shareable link for bios, posts and ads where the
  audience is mixed: shows the generated result and lets the visitor pick
  the browser app, App Store or Google Play (the App Store badge always
  first, per Apple's badge rules).
  Both accept `?ref=CODE` (Play install referrer) and `?pt`/`?ct`/`?mt`
  (App Store campaign tokens).

Store badges live in `public/img/badges/`, one App Store and one Google Play
badge per language (en/zh/es), black variants only. Sources: Apple's
https://toolbox.marketingtools.apple.com and Google's
https://play.google.com/intl/en_us/badges/. The Google PNGs had only their
transparent padding trimmed, so both badges can be matched by height. Never
alter the artwork (no recoloring, opacity, filters, borders, shadows or
rounding); show both at the same height (48px), App Store first, with at
least 12px of clear space around each.

## Demo assets
`public/img/` is generated from `../photo/r2-assets/templates` by
`node tools/prepare-assets.mjs` (requires the photo repo checked out as a
sibling). Re-run if the app's sample/template images change.
