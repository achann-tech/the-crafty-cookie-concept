# The Crafty Cookie — Design Concept Notes

I accept section 9.

## One-Sentence Original Idea
Because The Crafty Cookie never delivers ("we do not deliver EVER"), primarily schedules Friday shed pickups with a $40 minimum and 50% deposit, and customers rave about grabbing extra shed goodies when picking up a cake, this site pairs a real-photo bake-counter ledger with a sticky **Friday Shed Pickup Slip** that tracks the $40 minimum, calculates the 50% deposit, stamps one of the real open January 2027 dates, and prepares a copyable note for the existing Bakesy Order Request page.

## Design Decisions (Why They Fit This Bakery)
- **Real cakes & cookies first:** The opening viewport is a full-bleed edge-to-edge mosaic of real product photos (Black Bear 12" Cookie Cake, WV Pepperoni Rolls, Biscoff Cupcakes, 3-Tier Cake, Cinnamon Rolls, Dumpling Cake Pop) on deep hearth charcoal (`#13100f`) — no cream background, no serif headline, no illustrated cookie, and no rounded card rows.
- **Brand palette from the real storefront:** Retains The Crafty Cookie's dusty rose (`#9a5f5f`) alongside Appalachian pine (`#1f3a2e`) reflecting Mount Nebo, WV, paired with crisp butcher-paper gallery white (`#faf8f7`) and sharp `1px`-ruled editorial ledger rows.
- **Bakesy stays as the order engine:** Zero checkout, payments, database, or analytics. Order buttons link directly to the matching Bakesy category/product pages and the live Order Request flow (`https://bakesy.shop/order-request/new/81d20fed-ff60-4a15-919b-476c94c9cbfc`).
- **Prominent real storefront notice:** Surfaces Jennifer's live banner verbatim at the top ("I will no longer be taking orders for decorated sugar cookies — only printed ones.").
- **Demo rules:** Visible footer notice ("Unofficial design concept. Not affiliated with The Crafty Cookie.") and `<meta name="robots" content="noindex, nofollow">`.

## Sources Used (All Verbatim From Official Storefront)
- Storefront & Availability: https://bakesy.shop/b/the-crafty-cookie
- Order Request: https://bakesy.shop/order-request/new/81d20fed-ff60-4a15-919b-476c94c9cbfc
- Direct Product Link verified: https://bakesy.shop/b/the-crafty-cookie/products/12-in-cookie-cakes-1
- Categories (9): Party Items, Offerings, Cupcakes, Cakes, Gluten Free, Cookies, Cake Pops, Fall Collection, Holiday Rolls (`https://bakesy.shop/b/the-crafty-cookie/category/...`)
- Gallery (631 photos): https://bakesy.shop/b/the-crafty-cookie/gallery
- Reviews (245 ratings): https://bakesy.shop/b/the-crafty-cookie/reviews
- FAQs: https://bakesy.shop/b/the-crafty-cookie/faqs
- Verified Social Links:
  - Instagram: https://www.instagram.com/thecraftycokie72?igsh=NnluYjZmYnRjdGo%3D&utm_source=qr
  - Facebook: https://www.facebook.com/thecraftycookie72?mibextid=LQQJ4d
  - TikTok: https://www.tiktok.com/@the_crafty_cookie?_t=8p8PqKQAjs7&_r=1
  - SMS: `sms:+13046195070`

## Assets Requiring Permission Before Commercial Publication
All bakery photos, logo, text, and customer reviews remain the property of The Crafty Cookie / their respective owners and are referenced directly from `https://static-production.bakesy.app/` solely for this demonstration:
- Logo: `https://static-production.bakesy.app/bi7ynuwbpw3x0j2fsz9i65q765md`
- 49 product photos on `https://static-production.bakesy.app/...` (every individual URL is listed in `index.html` inside `ITEMS`, `GALLERY`, and `#heroMosaic`).
- Verbatim business bio, policies, FAQ rules, announcement banner, and 8 customer review quotes from Bakesy.

## Third-Party Licenses
- **Google Fonts (`Space Grotesk`, `Inter`, `IBM Plex Mono`):** SIL Open Font License 1.1 (free for commercial use).
- No JavaScript frameworks, libraries, or tracking scripts used (100% vanilla HTML/CSS/JS).

## What Could Not Be Verified
- Public email address (none listed on Bakesy).
- Individual direct `/products/...` slugs for all 48 other items beyond `12-in-cookie-cakes-1` (those rows link cleanly to their matching Bakesy category pages and the main Order Request flow).
- Individual written descriptions for items that have none published on Bakesy.
- Note: `Made To Order Sugar Cookies (piped)` still appears on Bakesy under Cookies despite the top banner announcing only printed sugar cookies are accepted; both facts are noted faithfully.
- Live availability beyond January–February 2027 (calendar snapshot taken Dec 30–31, 2026: Dec fully booked; Jan open dates 8, 14, 15, 21, 22, 28, 29; Feb open).
