# Way2Paisa — Mumbai/MMR catalogue continuation
**Date:** 1 December 2026 (afternoon/evening IST)
**Production site:** https://www.way2paisa.in
**Supabase project:** dqoxrsywknsgkxrdrxep

## Summary
Continued source verification and conservative publication readiness. Exactly four older Hiranandani Westgate 2BHK generic price quotations were archived; the published project was updated to display remaining 3/4BHK indicative prices without misleading stale 2BHK prices. Existing private Suraj Nova was enriched with November original RERA registration and an independently derived completion date. A genuinely new November registration, The Lakefront Residences in Chandivali/Powai, was added as an unpublished private research project linked to its registered legal promoter, without unit prices, images or guessed coordinates. The Embassy Citadel earlier cached historical 316 residence comparison is now absent from live page (current issuer 278 figure retained).

## 1. Hiranandani Westgate, Thane (published)
- UUID: `7d0157e3-24a2-4f40-a260-630ddd4ff826`
- Slug: `hiranandani-westgate-kavesar-thane`
- MahaRERA: **P51700077268**, unchanged.
- Developer primary: https://www.houseofhiranandani.com/residential-projects/thane/westgate confirms 2, 3, 4 BHK but advises buyer to request accurate current pricing. No identified, currently available promoter-released individual flat or total written cost verified.
- Project-specific independently advertised guide https://housiey.com/projects/hiranandani-westgate last updated **14 October 2026** quotes exact 2BHK carpet / all-inclusive combos **483 sq.ft ₹1.36Cr**, **661 ₹1.76Cr**, **677 ₹1.80Cr**, **757 ₹2.19Cr**. Prior Way2Paisa Oct11 prices were **₹1.31 / ₹1.73 / ₹1.75 / ₹2.14 Cr** for those same carpet figures, each lower than later guidance. Historical last-verified was Oct11. The guide's marketed 756 sq.ft 2BHK is marked Sold Out, and that size was NOT among Way2Paisa active records. The above later prices are indicative independent advertisements, **not** promoter-issued available flat price or stock.
- Archived **exactly four** old active 2BHK rows through explicit guarded SQL where source date Oct11 and exact carpet/price pair match. Retained the original configuration, registered-carpet claim, price and source URL in inactive inventory, with reason and preservation of audit.
- Kept **eight** older indicative 3/4BHK active rows **unchanged** with availability caveat. Recomputed published `min_price=2.76`, `max_price=5.58`, `min_carpet_sqft=977`, `max_carpet_sqft=1761` to reflect only retained quoted layouts. Main project `bhk_original='2, 3 & 4 BHK'` and description continue mentioning 2BHK project configuration, but say **2BHK price on request**; site project detail UI may emphasize 3 & 4 BHK inventory due to inventory-based component logic. The previous ₹1.31Cr 2BHK price is no longer current.
- Added project source `hiranandani_westgate_oct11_lower_2bhk_vs_oct14_exact_size_quote_20261201`.
- Live direct browser on 1Dec: https://www.way2paisa.in/projects/hiranandani-westgate-kavesar-thane **HTTP200**, x-nextjs-cache STALE ETag `u2iiwmqrek1rsp`, title **Hiranandani Westgate Thane | 3 & 4 BHK Indicative from ₹2.76 Cr**, starting price **₹2.76 Cr+**, **no old ₹1.31Cr+**.

## 2. Suraj Nova, Mahim West — existing PRIVATE candidate enriched
- UUID `bed1ba46-e37c-4584-bf61-7caf49fe2c10`, slug `suraj-nova-lobo-villa-mahim`, correct registration **PR1170002602806**, first-party NSE launch dated **21 November 2026** was already recorded from https://nsearchives.nseindia.com/corporate/SURAJ_21112026185124_Pressrelease.pdf .
- Two independent November MahaRERA-derived records https://askrera.com/projects/suraj-nova-pr1170002602806/ and https://nestasure.in/preview/PR1170002602806 consistently report new legal registration dated **20 Nov 2026**, *90 total recorded units* (one report distinguishes 3 rehab and 22 reserved), and original declared completion **31 December 2031**. A 0/90 booked count at initial RERA filing does NOT mean 90 flats are currently available, marketable, legally free-sale, or priced. Original government registration detailed certificate still needs primary verification, and user should not interpret Dec2031 as an unconditional legally binding buyer possession guarantee.
- Updated preexisting **private** `launch_date=2026-11-21`, launch stage, tentative `possession_date=2031-12-31` with explicit originally declared/needs reconfirm qualifier, enrichment and data quality flags. No new project created or published, no saleable stock, exact unit area/price or photographs added.
- Existing issuer 1/2BHK approximate carpet 374/600 stays marketing-level, while other internet source 1RK/size variants were not assumed legal.
- Evidence `suraj_nova_20261201_registry_completion_90_total_versus_saleable_gate`.
- Public detail https://www.way2paisa.in/projects/suraj-nova-lobo-villa-mahim returned expected HTTP404 — still PRIVATE.

## 3. The Lakefront Residences, Chandivali/Powai — one new PRIVATE project
- Confirmed unique no-duplicate MahaRERA **PR1180002602802**. Two independent MahaRERA-derived sources: https://askrera.com/projects/the-lakefront-residences-pr1180002602802/ and https://reragenie.com/p/the-lakefront-residences-chandivali-nnfybcv8/ report registration **20 Nov 2026**, legal promoter **Powai Lake Residential Private Limited**, 256 total RERA units across 5 wings, and original declared 31 Dec 2031 completion. Figures are at registration time and not a currently saleable allocation.
- Independent project catalogue https://housing.com/in/buy/projects/page/377884-powai-the-lakefront-residences-by-powai-lake-residential-private-limited-in-powai advertises 3/3.5/4/5BHK, prices on request and assorted plan sizes. Separate promotional landing https://hines-powai.in/ uses **Hines Powai**, '250 Residences' and ₹5.35Cr+ starting headline, but its authority as legal promoter's offer and association with exact registered project **has not been confirmed**; 250 promotional claim versus 256 RERA total cannot be equated to unsold stock. Do NOT publish that price or imagery, or attribute Hines as legal developer.
- Created one **inactive** developer `Powai Lake Residential Private Limited`, and one **inactive/unverified private project** `the-lakefront-residences-chandivali-powai`. Linked existing Powai location, preserved unique MahaRERA, left `min_price/max_price/min_carpet_sqft/max_carpet_sqft=NULL`, `hero_image_url=NULL`, no inventory records, no guessed map coordinates. Research text carefully explains original 256 total RERA units are NOT current available 256 free-sale units.
- Evidence sources `lakefront_20261201_two_registry_mirrors_256_units_not_stock` and `lakefront_20261201_independent_branded_marketing_discrepancy`.
- Public URL https://www.way2paisa.in/projects/the-lakefront-residences-chandivali-powai returned HTTP404, as expected.

## 4. Other reviewed projects — no evidence for changing prices
- **Modirealty Rudraksh, Kandivali West**, PR `PM1180002502054`: first-party https://modirealtyrudraksh.com/ markets 2/3/4/5BHK but no current promoter apartment-numbered costs. Project-specific independent price guide https://housiey.com/projects/modirealty-rudraksh last updated 22 Sep 2026 mirrors the sampled active price matrix, though one project overview paragraph says 4BHK min '1694' while its FAQ lists **1649** sq.ft, the latter matching stored unit. Since there is an internal source typo and no precise first-party unit plan contradiction, kept all 13 active quotes unchanged. Avoid overreacting to generic page prose.
- **Navkar Shatrunjay, Andheri West**, PR `PR1180002500288`: first-party https://navkar.co/navkar-shatrunjay/ explicitly markets **3/4/5BHK and Jodi Flats**; therefore cannot conclude every combination is forbidden or inaccurate. The existing 2 Jodi-priced rows remain clearly marked requiring sanctioned joining approval and paired available flats. Project-specific secondary guide last updated 20 Sep 2026 agrees with priced sample matrix for 3BHK, and gives general categories but no new numbered flat sale status. No change; actual independent joining approval required before treating Jodi as one saleable combined registered residence.
- **Aaradhya OnePark, Ghatkopar East**, RERA `P51800054477`: MICL first-party https://www.micl.com/project/aaradhya-onepark/ confirms legal promoter MICL Creators LLP, registration and project identity. Project-specific independently priced matrix https://housiey.com/projects/aaradhya-one-park last updated 14 Nov 2026 has matching active 3/4BHK price examples, and the 1353/1382sqft sold-out layouts do not match any Way2Paisa active 3BHK sizes. No unsupported archival or repricing.

## 5. Embassy Citadel — pending last-cycle ISR cache issue CLOSED
- Last cycle's public description was corrected to current 1 Dec 2026 issuer release **278 residences** and older 316 historical comparison was removed in Supabase.
- This cycle the production direct browser page https://www.way2paisa.in/projects/embassy-citadel-embassy-worli **HTTP200**, x-nextjs-cache STALE ETag `2c4ydwnjrx1t4r`, displayed **278 residences** in project description and **no 316 residences** reference. The old independent price ₹14Cr+ remains indicative; no reprice or new unit added.

## 6. Final SQL counts and live-site checks
- Total project rows **1,909** (was 1,908; one new **private** Lakefront).
- Published project rows **683** (unchanged), private **1,226**.
- Published Mumbai/MMR **487**, private Mumbai/MMR **1,142**.
- Active published Mumbai/MMR inventory priced examples **1,642** (was 1,646; exactly four Hiranandani Westgate old prices archived, no reprices to retained units).
- Active inventory attached to private Mumbai/MMR projects **0**.
- Published Mumbai/MMR projects with zero live-priced active inventory **18**, with missing approved hero **13**, numeric price/area leakage on zero-stock **0**.
- Four source-audit records, one new private project and developer, one private project enriched, one published project repriced-by-archival only.
- Production `https://www.way2paisa.in/sitemap.xml` **HTTP200** and **683 /projects/** URLs; both private launch URLs return HTTP404.
- No developer emails, no new public projects published, no prior public project deactivated, no current retained sale price overwritten, no GoDaddy redeploy.

## Next work
1. Prioritize independent verification of actually allocated numbered promoter sale flats and complete price for Mumbai/MMR private projects with a first-party launch and licensed genuine project media.
2. Continue conservative date-specific price drift checks. Preserve time/charge-basis and do not treat an indexed historic sale price or RERA total-unsold count as live bookable promoter inventory.
3. Do not use possible third-party marketing names or copyrighted assets before developer/legal promoter authorization.
