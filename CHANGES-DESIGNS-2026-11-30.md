# Designs tab update — 2026-11-30 (local preview only)

Base: 6b26db6 (main). Nothing committed, pushed, or deployed.

## Files changed
- `index.html` — replaced the 10 old Designs tiles (lines 49-108) with 29 tiles generated from `designs-manifest.csv` (order, display_title, shop_url used as given, em dashes kept). First 4 eager, rest `loading="lazy"`. New art uses `<picture>` (WebP source + PNG `<img>`, 1000x1000). "If I Can't Fix It" is unchanged: plain JPG `<img>`, 1200x1200, same URL. I'm Not Sleeping and Nana Mode Activated get class `tile-img tile-img-dark`. Shirts, Hoodies, Hats, banner, hero, About, footer untouched.
- `styles.css` — added `.tile-img-dark{background:#141414}` (one line).
- `assets/designs/` — added 28 PNG + 28 WebP files (copied with no-overwrite). Old JPGs kept in place; only `if-i-cant-fix-it.jpg` is still referenced.
- `CHANGES-DESIGNS-2026-11-30.md` — this file.

## Not changed
`script.js`, `products.json` (no `designs` array added), `CNAME`, `.nojekyll`.

## Deviations
- Existing Designs tile `aria-label`/alt text pattern ("<name> design", "<name> design artwork") kept for new tiles.
- The 9 replaced tiles keep their original shop URLs (match manifest).
- Not browser-tested; checked by markup count only.
