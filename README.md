# Rent Calculator Nigeria — Total Move-In Cost

Single-file static site (inline CSS/JS in `index.html`), built 2026-12-30 per
`~/workspace/nigeria-calculators/RULES.md`, the Rent section of
`~/workspace/nigeria-calculators/research.md`, and sections 0/4/5/12 of the website method.
Scope (P6): national calculator + Lagos warning box, no state selector.

Placeholder live URL: https://rent-calculator-nigeria.pages.dev/
(canonical, OG, Twitter, sitemap, robots and cross-links use it until Cloudflare assigns the real URL;
if Cloudflare adds a suffix, update all of them and re-push — method section 7.4).

## Files
- `index.html` — calculator, guide cards, How It Works, FAQ, sources, disclaimer, cross-links, 13 ad placeholder slots.
- `404.html` — `noindex,follow`, home link.
- `sitemap.xml` — homepage, lastmod 2026-12-30.
- `robots.txt` — allow all, sitemap line on placeholder URL.
- `og.svg` — unique house/key share image for this topic.
- `README.md` — this file.

## Inputs
Annual rent (₦/yr), years demanded in advance (0.5 steps), agency % , legal %,
caution deposit (% of annual rent or flat ₦), annual service charge, other one-off fees,
optional monthly take-home pay. Example values pre-filled (research test T1).
Financial inputs are never stored or sent; only the light/dark theme choice is kept in localStorage.

## Formula
- Advance rent = annual rent × years
- Agency / legal = % × **one year's rent** (fee base stated on-page; check your quote — I13)
- Caution = % × annual rent, or flat amount; always treated as refundable
- Move-in total = advance + agency + legal + caution + first-year service charge + other fees
- Non-refundable = total − caution; refundable = caution
- Monthly rent = annual ÷ 12; monthly with service = (annual + service) ÷ 12
- Move-in spread = total ÷ (years × 12), labelled as cash spread, never as rent
- Rent-to-income = monthly rent + service charge ÷ monthly take-home pay;
  30% shown only as a budgeting rule of thumb, explicitly "not a Nigerian legal limit" (I15)

## Lagos warning (date-stamped on page, checked 30 Dec 2026)
- Tenancy Law of Lagos State 2011 s.4: new-tenant advance cap **1 year**
  (sitting monthly 6 months, sitting yearly 1 year); exempt: Apapa, Ikeja GRA, Ikoyi, Victoria Island.
- LASRERA Law 2021 s.32: agency cap **10% of total rent collected** (15% combined, multiple permit holders).
- Lagos bill passed 4 Dec 2026 (5% agency cap) — assent unconfirmed 26–29 Dec 2026, not law yet (I14).
- Entering >1 year advance flags the warning box dynamically.

## Sources
- Lagos State Government / LASRERA: https://lagosstate.gov.ng/news/Housing%20and%20Lands/view/685588c05e4c9d6cecaa165a
- Tenancy Law of Lagos State 2011: https://namlasuniosun.org/preview/tenancy-law
- https://shareroom.ng/guides/renting-rules-lagos
- https://propertypro.ng/blog/estate-agents-and-agency-fees-in-nigeria/
- https://propertydome.com/lagos-passed-the-tenancy-bill-it-is-not-law-yet/

## Verification (2026-12-30)
- JS syntax: extracted inline scripts, `node --check` passed.
- Duplicate IDs: none (26 IDs).
- JSON-LD parses (Organization + WebSite + BreadcrumbList + FAQPage).
- Ad placeholder slots: exactly 13 (728x90 ×5, 300x250 ×4, 320x50 ×2, 160x600 rails ×2),
  each with size/slot data attributes; no ad scripts, no invented keys.
- Math, run against the actual page JS with a DOM stub:
  - T1 Lagos 1yr: rent ₦1,800,000, agency/legal/caution 10% each, service ₦150,000, income ₦600,000
    → total ₦2,490,000.00, non-refundable ₦2,310,000.00, refundable ₦180,000.00,
    monthly ₦150,000, with service ₦162,500, rent-to-income 27.1%. PASS
  - T2 2yr: rent ₦3,000,000, agency 10%, legal 5%, caution 10%, service ₦300,000, income ₦800,000
    → advance ₦6,000,000, total ₦7,050,000.00, monthly ₦250,000, with service ₦275,000,
    rent-to-income 34.4%. PASS
  - Edge (blank/zero/negative/non-numeric, flat caution, no income): no NaN/Infinity, affordability hidden. PASS
- Overflow scan: no fixed pixel widths that can overflow 390px except max-width container and
  desktop-only rails (≥1420px); leaderboard collapses to 320px on mobile; amounts wrap.

## Enemy-eye flaws found and fixed
1. Breakdown amounts used `white-space:nowrap` — huge values could overflow 390px. Now wrap anywhere.
2. Sticky bottom banner (90px desktop) exceeded body bottom padding (76px) and could cover footer text.
   Padding now 112px desktop / 76px mobile.
3. Header logo (black square) disappeared against the black dark-theme header. Added theme-aware outline.
4. Caution % above 100% had no sanity warning (agency/legal did). Warning now covers all three.
5. Checked and kept: fee base stated twice (result panel + Lagos box), caution never counted as cost,
   move-in spread never labelled rent, 30% never presented as law, no financial input persistence,
   aria-live total, labelled inputs, visible focus, ≥44px tap targets, no emoji logo.

## TODOs before launch
- [ ] Replace placeholder URL everywhere if Cloudflare assigns a suffixed subdomain.
- [ ] Insert the single Google Search Console verification meta tag (HTML comment marks the spot; do not invent).
- [ ] Re-check Lagos tenancy bill assent (5% agency cap) and update warning + date stamp.
- [ ] Live mobile (390px) verification after deploy: toggle, calculator, slots, no overflow (method "done" rule).
- [ ] Confirm the other six cross-linked sites are live before Search Console submission.

- Ads implemented locally 2026-12-30: real Adsterra clean banner units (728x90/300x250/320x50/160x600) in all 13 slots via same-origin `ad-frame.html` (key/size whitelist validation). Pending: push, deploy, live verification. Note: Adsterra has no finance category (Other used) and no gambling blocklist control was found; adult ads OFF. Gambling is not claimed blocked.

- Mobile ad-placement polish 2026-12-30: result amounts nowrap (no mid-number splits), tables fit 390px, sticky-ad footer padding + safe-area, exact-size centred ad slots, 44px tap targets. Pending: push, deploy, live mobile check.
