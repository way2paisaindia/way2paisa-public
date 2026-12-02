# Way2Paisa — New Mumbai/MMR + Dubai project intake
**Date:** 2 December 2026, India Standard Time
**User request:** Continue autonomously and add new projects in Mumbai/MMR and Dubai.
**Production:** https://www.way2paisa.in
**Supabase project:** dqoxrsywknsgkxrdrxep
**GitHub:** way2paisaindia/way2paisa-public

## Result (actual database work)
**Six truly new PRIVATE project records inserted:** Mumbai/MMR **3**, Dubai **3**.
**One EXISTING private project enriched, not duplicated:** formerly `Lodha Worli Residential` now display `Lodha Elise — Worli`, same RERA/UUID/slug.
**Three new inactive legal promoter records** created for MahaRERA-registered entities:
- Hrub Infra Projects Private Limited — Avhad Millate
- Rishabraj Estate Developers Private Limited — H. Rishabraj Aranya
- Kuldeepak Construction — Amrut Greens

**No new project publicly published**, because each inserted record lacks confirmed current promoter-issued seller-release of a named available unit/plot, fully costed quote and/or licensing authorisation for project photographs. Dubai DLD registrations have NOT been invented. All six have `active=false`, `verified=false`, `min_price/max_price=NULL`, `hero_image_url=NULL`, **zero active inventory/media records**, and public customer URL HTTP404 as expected.

## 1. Mumbai — newly registered project records (3)

### Avhad Millate, Mahim West
- **New slug** `avhad-millate-mahim-west` — registered **PM1170002602672**, November **6, 2026**.
- Legal promoter: **HRUB INFRA PROJECTS PRIVATE LIMITED**, not automatically public marketing group Avhad Group.
- Source https://askrera.com/projects/avhad-millate-pm1170002602672/ and independently https://reragenie.com/p/avhad-millate-mahim-west-mj2mgcb7/.
- This is a **mixed slum rehabilitation + residential registration**, two buildings A/B and **385 total units**, of which a registry-derived source says **320 held outside open sale for rehabilitation**. Those 385 MUST NOT be presented as 385 available buyer flats; no current promoter-numbered available flat, carpet, floor, seller-authorised all-in quote, imagery permission or exact map pin. Original proposed completion Dec2031 is RERA-derived, not promise.
- Inserted private research and source row.

### H. Rishabraj Aranya, Borivali West
- **New slug** `h-rishabraj-aranya-borivali-west`, **PM1180002602827**, registered in November 2026.
- Registry-derived https://askrera.com/projects/h-rishabraj-aranya-pm1180002602827/ identifies statutory developer **Rishabraj Estate Developers Private Limited**.
- 35-floor single building; **287 total registered units with 96 rehabilitation and 141 reserved** according to filing-derived report. Never infer a remaining 50 flats are available open-market inventory; current promoter allocation/price still missing. Original proposed completion Dec2030.
- Public corporate group portfolio https://hrishabraj.com/projects confirms group identity but does not supply a named Aranya saleable unit/price or permissions. Maintained private.
- Created separate legal developer (not silently same corporate group) and project source.

### Amrut Greens, Kalyan (MMR)
- **New slug** `amrut-greens-kalyan`, **PR1330002602864**, November 2026 registration.
- Legal registered developer **Kuldeepak Construction**, partnership, as https://askrera.com/projects/amrut-greens-pr1330002602864/.
- 8-floor one-building residential registration; **29 registered units including 13 rehabilitation allotments**, not a list of developer available flats. Original target April2028 derived from filing. Exact current promoter-issued apartment number, free-sale carpet, final fee-inclusive price, address pin and photo rights not independently established.
- One private legal developer and source record added; 0 buyer-visible stock.

## 2. Dubai — new private project candidates (3)

### Binghatti The Arts District — Al Rowaiyah First
- **New slug** `binghatti-the-arts-district-al-rowaiyah`.
- First-party https://www.binghatti.com/en/projects/the-arts-district HTTP200 identifies separate project brand and live registration of interest.
- November 2026 partner prelaunch research (e.g. https://victory-h.com/projects/the-arts-district-by-binghatti/) suggests initial studio, 1 and 2 BR units and *indicative EOI* starting about **AED 525,000**, but first-party landing does **NOT** publicly provide a valid named currently available flat with dated binding price, DLD project ID or verifiably licensed agent image rights. Some publicity gives 23 Nov EOI opening and another 28 Nov: cannot represent a definite developer sale start.
- No invented DLD number, no structured price or current inventory, no publicly reused official image.

### DAMAC Sorrento Lagoon Views — DAMAC Lagoons
- **New slug** `damac-sorrento-lagoon-views-dubai`.
- Original developer https://www.damacproperties.com/en/communities/damac-lagoons/projects/sorrento-lagoon-views/ HTTP200 explicitly confirms **studios and 1-bedroom apartments** and **promotional FROM AED 680,000***, not a unique currently unbooked unit offer.
- Multiple marketer "Tower C/D" quotes are inconsistent and not tied to a verified named DLD building / flat and final costs. Preserve base from promo in **internal `price_original` only**; leave all structured prices/inventory null. No DLD ID assumed.
- DAMAC-hosted hero/gallery are *available source illustrations*, not proven agent commercial reuse permission; no media activated.

### Sobha The Woods Horizon — Sobha Sanctuary, Dubai Land
- **New slug** `sobha-the-woods-horizon-dubai`.
- Genuine first-party https://sobharealty.com/properties-in-dubai/sobha-sanctuary/the-woods-horizon and Sobha catalogue https://sobharealty.com/apartments-for-sale-in-dubai .
- Developer first-party clearly distinguishes **1 and 2 bedroom apartments**, project-wide **from AED 1.09M* (subject to inventory availability)**, handover marketed **2029**, and **SUITE vs BALCONY vs TOTAL** designs:
  - Typical 1BR suite **494.92 sqft +51.77 balcony =546.70 total sqft**
  - Several 2BR suite **795.99–868.22 sqft** and total with balcony **863.59–963.80 sqft**.
- These are typical designed layouts, not documented currently saleable named flats or DLD legal saleable area / inventory; NO automatic unit pricing and no source image reuse.
- IMPORTANT DISTINCT IDENTITY: `Sobha The Woods Horizon` is *apartments*, not the existing **published villa** project `Sobha The Greens at Sobha Sanctuary` DLD Project 4531. No cross-publication or duplicate records.

## 3. Existing duplicate found and safely enriched
- **Lodha Elise — Worli**, official developer https://www.lodhagroup.com/projects/residential-property-in-mumbai/lodha-elise-worli, legally **PR1170002502174**.
- Instead of inserting a duplicate project, found preexisting private generic `Lodha Worli Residential` UUID `1a7db4e5-cbf6-42e0-8848-b41167accec0`, existing slug `lodha-worli-residential`, same RERA.
- Updated existing **PRIVATE** record display name to Lodha Elise, description, source, statutory registration and source flags, plus first-party issuer Oct15 lifestyle article https://www.lodhagroup.com/blogs/lifestyle-and-culture/lodha-elise-where-life-takes-a-beautiful-turn .
- No current promoter-numbered flat/carpet/complete quote/approved reusable image established; remained unpublished. No slug/UUID changed.

## 4. Duplicate filters that prevented bad additions
- Dubai **Emaar Vista Ridge** and **Sobha The Greens at Sobha Sanctuary** already published; **RAW District 2** already in private database. No duplicates.
- Mumbai **Lodha Belmont/Richmond County**, **Hiranandani Bluecrest**, **Veena Sky Park**, **Godrej Bandra Bay**, **DGS Sheetal Sangam**, **Supreme Boulevard Wing C**, **32 Vakratunda Vedanta** already in database at relevant phase. No duplicate inserts.
- **Kalpataru Aurevia Tower 5**, PR1260002602690, was initially suggested by a broad area report but independently cross-checked against official RERA-derived https://askrera.com/projects/kalpataru-aurevia-tower-5-pr1260002602690/; it is **Wadgaon Budruk/Sinhgad Road, Pune**, **NOT Mumbai/MMR**; correctly EXCLUDED.

## 5. Database and live production checks
- Total projects **1,915** (from 1,909, exactly six inserted).
- Public projects **683** unchanged; private **1,232**.
- Public Mumbai/MMR **487**, private Mumbai/MMR **1,145** (prior 1,142; +3); public Dubai **196**, private Dubai **76** (prior 73; +3).
- Active published Mumbai/MMR indicative inventory **1,630**, unchanged. Active inventory on private Mumbai/MMR/Dubai **0**.
- **6/6** newly created records confirmed in SQL **private, unverified, price-null and hero-null**, project source evidence records **6**; Lodha alias source evidence **1**.
- Direct read-only production browser:
  - https://www.way2paisa.in/sitemap.xml **HTTP200**, contains **683** public `/projects/` URLs, unchanged.
  - Public search `/properties?market=Mumbai` HTTP200, `/properties?market=Dubai` HTTP200.
  - Six new private project URL slugs plus old Lodha Worli private slug all correctly returned **HTTP404**; no accidental buyer-facing false inventory or image.
- No current selling price was overwritten; no existing public project deactivated; no email to developers; no GoDaddy redeploy; no copied third-party logo, no automated external image publication.

## 6. Actual release gates
To PUBLICLY PUBLISH any of these projects, source:
1. Developer/promoter or authorized sales channel confirms currently available named unit (or numbered plot), full exact saleable area, correct DLD/MahaRERA phase and cost **including applicable fees**, availability timestamp.
2. Legal launch-stage/occupancy/completion and promoter authority checked against the named registration; special-care slum rehab/reserved quotas not marketed as free-sale stock.
3. Project-specific real images with documented channel partner commercial-reproduction permission; original vendor site simply providing public CDN photos is not proof of a licence.
4. Guarded update of inventory + full project completeness flags, then verify customer detail HTTP200 and sitemap increment; log changed prices, dates, media and source approvals.

The user asked to *add new projects*, and the **six private research additions were completed now**. Increasing public count without verified saleable stock would mislead customers; additional source/permission checks are an outstanding separate release task.
