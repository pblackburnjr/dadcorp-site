# Cache-bust original Shirts tiles + Kid Hugs typography (2026-11-30)

Branch: cachebust-kid-hugs-20261130 (local only; nothing committed, pushed or deployed).

## Added (copied from inputs)
- assets/shirts/{bank-of-dad,im-not-sleeping,ask-your-mother,if-i-cant-fix-it,measure-once-cuss-twice,rule-1,detour,unsubscribed,grandmas-house,gigi}-v2.jpg
- assets/shirts/coffee-chaos-kid-hugs.jpg
- assets/designs/coffee-chaos-kid-hugs.png, assets/designs/coffee-chaos-kid-hugs.webp

## Changed
- index.html: 10 Shirts tile srcs -> `-v2.jpg`; coffee Designs tile (aria-label, webp srcset, png src, alt, h3) and Shirts tile (aria-label, src, alt, h3) -> Kid Hugs title and new filenames.
- products.json: 10 originals' `tile` and `shirt_tile` -> `-v2.jpg`; coffee entry `title`, `display_title`, `tile`, `shirt_tile`, `design_tile` updated.

## Unchanged / deviations
- Coffee `id` kept as `coffee-chaos-kiss-hugs` (stable key). Old unversioned JPGs and old kiss-hugs assets left on disk.
- No styles.css, script.js, other tabs, banner, hero, footer, CNAME changes. No query-string busters.
- Deviation: none.
