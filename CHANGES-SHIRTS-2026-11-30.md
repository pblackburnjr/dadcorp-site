# Shirts tab update — 2026-11-30 (branch shirts-tab-20261130, preview only)

Source: shirts-manifest.csv and images/ from dadcorp-site-shirts-tab-inputs-20261130 (read-only).

## Files changed
- `index.html` — replaced the contiguous block of 10 Shirts tiles with 29 tiles in manifest order (after Designs, before Hoodies). Markup matches the existing pattern. Titles, shop URLs, price, details and color counts come straight from the manifest.
- `products.json` — `shirts` array now has all 29 tees in the same order (display_title, price, tile/shirt_tile, buy_url, details, color_count). `hoodies` and `hats` untouched.
- `assets/shirts/*.jpg` — overwrote 9 existing JPGs with the new 1200×1200 model photos; added 19 new JPGs. `if-i-cant-fix-it.jpg` was byte-identical, so it is unchanged. No files deleted.

## Notes / deviations
- Original 10 tiles keep their existing long alt/aria-label text. The 19 new tiles use "<display_title> T-Shirt" because the manifest has no full product title.
- New `products.json` entries use `design_tile` = `assets/designs/<catalog_slug>.png` (these files exist). Designs tab markup was not touched.
- No changes to styles.css, script.js, Designs/Hoodies/Hats, banner, hero, About, footer, CNAME. No git add/commit/push.
