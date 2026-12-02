# Way2Paisa catalogue continuation — 2 December 2026
**Work:** Mumbai/MMR + Dubai new-project registration and source checks
**Database:** Supabase `dqoxrsywknsgkxrdrxep`
**Production:** https://www.way2paisa.in
**User standing constraints:** Mumbai/MMR priority; add Dubai in parallel; never invent a unit/price or claim currently bookable stock from total registration; preserve original quote history; no third-party property portal logos or brands on customer pages; do not email developers; do not redeploy GoDaddy.

## Verified outcome
- **Four new distinct PRIVATE research projects** created after exact RERA/name/slug duplicate checks: two Mumbai/MMR, two Dubai.
- **Four new inactive developer profiles** for registered/legal or marketed developers; Dubai profiles indicate that the specific DLD legal contracting entity still needs verification.
- **Four dated `project_sources` research notes** saved, and four complete private `enrichment_notes` explaining release blockers.
- **Zero new PUBLIC projects:** none of the four candidates has a currently identified numbered buyer-saleable unit with complete dated price, confirmed DLD/MahaRERA allocation and reuse-authorized project imagery. All four inserted with `active=false`, `verified=false`, `min_price/max_price=NULL`, `hero_image_url=NULL`, no invented map pins or photos, and zero active inventoried stock.
- Kept all existing public projects, existing prices, media, private/duplicate/sold-out statuses and GoDaddy deployment untouched.

## 1. NEW Prestige Point, Mira Road East
- `slug=jay-maa-prestige-point-mira-road-east`, market `MMR`, preliminary `category=apartment` but **legally mixed-use** (confirm approved unit class before any sale).
- **MahaRERA PM1330002602626**, granted **3 November 2026**, legal promoter **Jay Maa Builders & Construction LLP**, NOT national Prestige Group.
- Registered location: Hatkesh / Village Ghodbunder, Mira Road East, near MBMC Bhaji Market and GCC Club, Maharashtra 401107.
- RERA-derived https://askrera.com/projects/prestige-point-pm1330002602626/ and cross-check https://www.rerainspector.com/projects/67192/PM1330002602626, independent marketed https://www.squareyards.com/jay-maa-prestige-point-mira-road-east-thane-npd-347735.
- Filed **38 total mixed-use units**, of which **7 rehabilitation** allocations cannot be marketed as new developer sale stock; the original registration completion is **April 2031**. Historical 0 sold at filing does NOT establish 31 available released units. Specific approved residence/shop classification, legal carpet, seller mandate and full cost must be obtained.
- Added one inactive dedicated legal developer record; no image or price.

## 2. NEW Swastick Angarika, Bhayandar East
- `slug=swastick-angarika-bhayandar-east`, market `MMR`, conservative `category=other` pending mixed-use approved breakdown.
- **MahaRERA PM1330002602754**, granted **13 November 2026**, legal promoter **Angarika Swastick Infra LLP**.
- RERA-derived primary registry links https://askrera.com/projects/swastick-angarika-pm1330002602754/ and https://nestasure.in/preview/PM1330002602754. Registered in **Bhayandar East, Thane district**, not automatically Mira Road East despite broad secondary marketing locality.
- Filed **64 total mixed-use units** across one building, original **December 2030** completion. The initial "0 booked" is historic filing data, not currently available 64 units. Residential vs commercial sanctioned use, flat/shop numbers, legally measured area, costs and photo rights have not been verified.
- Created one inactive legal developer; no price / map / images / live stock.

## 3. NEW YIGO LUXE, Dubai Silicon Oasis
- `slug=yigo-luxe-dubai-silicon-oasis`, market `Dubai`, category `apartment`, linked preexisting Dubai Silicon Oasis locality.
- Genuine **original company** launch https://yigogroup.com/en/ArticleShow.asp?ArtID=62 (not a portal). It explicitly dates public launch **19–20 October 2026**, and a follow-up first-party news https://yigogroup.com/en/ArticleShow.asp?ArtID=63 in **November 2026** describes buyer services / potential Golden Visa application assistance.
- Developer marketed as **YIGO Developments / Yangtze International Group**; registered DLD project contract legal promoter entity remains subject to official record confirmation, even though other platforms may name Yangtze International Real Estate Developer LLC.
- Company describes **32 floors / 118 metres, 355 residential homes plus 9 retail units**, 5 flexible suite formats from **Studio + Suite** to **1+1+1 Royal Suite**, common amenities and handover target **Q4 2029**. These are NOT 355 unbooked currently available flats.
- Original company says pricing / payment plan detail is available at showroom, not a currently live numbered flat/total AED price accessible in approved public records. Do NOT publish generic golden visa assurances; eligibility depends on legal policy and applicant.
- No verified DLD project number; no invented price, registered unit area, booking status, or reuse-licensed gallery. One inactive branded developer record created.

## 4. NEW Eltiera Views, Jumeirah Islands
- `slug=ellington-eltiera-views-jumeirah-islands`, market `Dubai`, category `apartment`.
- First-party https://ellingtonproperties.ae/en/property-for-sale/eltiera-views-jumeirah-islands and company Coming Soon announcement https://ellingtonproperties.ae/en/media-center/news/ellington-properties-announces-the-coming-soon-campaign-of-the-highly-anticipated-eltiera-views.
- **A DISTINCT project from Eltiera Heights** as developer explicitly says it follows the Heights project. Marketed **1–3 bedroom apartments plus 3/4 bedroom penthouses** in Jumeirah Islands, with clubhouse, wellness and communal amenities.
- Original source positions this as a **Coming Soon** campaign, not reliable evidence of currently unbooked sales allocation. DLD certificate, unit area, exact flat/penthouse, complete AED cost, SPA handover and commercial media license unverified.
- New inactive Ellington Properties Dubai brand reference created; legal project-specific contracting developer to verify. No media copied, no price invented.

## 5. Exclusions and sold-out / duplicate safeguards
- **RAW District 2 by Imtiaz** (existing `raw-district-2-by-imtiaz-jebel-ali`, DLD Project **4526**) previously verified *original developer sold out at launch*, source https://imtiaz.ae/news-and-press/imtiaz-records-another-launch-day-sell-out-with-aed-15-billion-raw-district-2. A fresh 1 December 2026 DLD launch-index entry does NOT override original developer sold-out status or prove new stock. Existing private status preserved; no new duplicate or price imported.
- **Element by IMAN, Dubai Science Park** first-party https://www.imandevelopers.com/media-centers/element-by-iman-in-dubai-science-park-sells-out-in-one-hour dated **28 Nov 2026** states all **158 residences sold out within one hour**. Historical launch starting **AED 684,000** is NOT current available developer flat pricing. Explicitly NOT imported as a bookable unit or inflated publication pipeline.
- Exact duplicate checks also excluded already published Palace Residences Hillside Tower A and other Dubai phase/name aliases; no cross-phase image use.
- Recent 1/2Dec official developer or DLD listing activity never by itself proves a new physical phase has fresh buyer-saleable inventory.

## 6. Production and database verification
- SQL final: **1,923 total**, **683 published**, **1,240 private**.
- Public Mumbai/MMR **487**, private Mumbai/MMR **1,149**. Public Dubai **196**, private Dubai **80**.
- Public active priced inventory **1,630 Mumbai/MMR**, **690 Dubai** (no changes); private MMR+Dubai active priced stock **zero**.
- Published Mumbai/MMR with zero stock **18**, missing genuine hero **13**, unchanged.
- All four new records checked `active=false AND verified=false AND min_price IS NULL AND hero_image_url IS NULL`; 4 new `project_sources` with field `new_mmr_dubai_project_primary_or_registry_intake_20261202`.
- Direct read-only production browser HTTP checks:
  - `https://www.way2paisa.in/sitemap.xml` HTTP **200** with **683** public project URLs (cache marked STALE but count matches SQL).
  - Mumbai and Dubai public search pages both HTTP **200**.
  - Four new private detail URL paths:
    `/projects/jay-maa-prestige-point-mira-road-east`,
    `/projects/swastick-angarika-bhayandar-east`,
    `/projects/yigo-luxe-dubai-silicon-oasis`,
    `/projects/ellington-eltiera-views-jumeirah-islands`
    all **HTTP 404**, as expected for private release gated projects.
- No public project was removed, no public selling price was changed, no third-party media replicated, no outgoing developer email, no hosting deployment.

## 7. Next publication-ready actions
1. Prioritize one named currently unbooked developer-released unit/plot, correct legal DLD/MahaRERA stage and carpet, dated complete price including statutory costs, source and explicit imagery rights for Mumbai/MMR then Dubai.
2. Check real available/resale inventory separately from historical registration "unsold" numbers and marketing brochures, and avoid relabeling a marketed total area as statutory RERA carpet.
3. Only then perform guarded public listing activation and verify HTTP200 plus sitemap increments. Until then the six and four recent new intakes remain private as required for data integrity.
