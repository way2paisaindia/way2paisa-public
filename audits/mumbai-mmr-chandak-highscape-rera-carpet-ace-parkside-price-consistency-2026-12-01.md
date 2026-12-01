# Way2Paisa — Mumbai/MMR continuation: carpet classification and pricing consistency
**Working date:** 1 December 2026 evening IST.
**Supabase project:** `dqoxrsywknsgkxrdrxep`
**Production:** https://www.way2paisa.in
**Repository:** `way2paisaindia/way2paisa-public`
**Safeguards:** No new live-priced flats without dated promoter-numbered sale release; never relabel developer TOTAL as RERA carpet. No invented unit/floor or photographer copyright permission. No seller/developer emails, no GoDaddy redeploy, no existing published project unpublished, no historical prices overwritten, no consumer-site competitor portal branding.

## 1. Chandak Highscape City 1A, Chembur: primary developer floor plan differentiates RERA carpet and TOTAL

- Published existing project `chandak-highscape-city-chandak-group-chembur`, ID `32dcbe43-f11d-4b19-ba5c-46703c2b2e4c`, MahaRERA **P51800055726**.
- First-party primary project https://www.chandakgroup.com/chandak-highscape-city-chembur-east and directly attributable developer-hosted floor plan booklet https://cdn.chandakgroup.com/chandakgroup/uploads/media/source/SKYLINE_Tower_1_Booklet_XusT.pdf . The brochure carries Chandak branding and phase-1A registration on plan pages. The site's generic configuration navigation is **not** sufficient to establish an exact sanctioned combination; however the primary **Skyline Tower 1 floor plan booklet DOES explicitly depict Jodi marketing combinations**.
- First-party brochure specifically separates **RERA CARPET + ADDITIONAL AREA = TOTAL MARKETED AREA**, in square feet:
  - 2 BHK (Unit 4) **625 RERA +36 additional =661 TOTAL**.
  - 3 BHK (Units 1/2) **812 RERA +36 =848 TOTAL**; another typical 3 BHK unit (8/9) is **809 RERA +39 =848 TOTAL**. Therefore a 848 total-market listing cannot even be mapped to one uniquely specified legal carpet without exact unit number.
  - 1+2 Jodi units 3&4 **1,037 RERA +35 additional =1,072 TOTAL**.
  - 1+3 Jodi units 7&8 **1,222 RERA +38 additional =1,260 TOTAL**.
  - 3+3 Jodi units 1&2 **1,633 RERA +74 additional =1,707 TOTAL**.
  - Separate market guide Jodi 1+3 **1,328** sq.ft was not mapped to any identified currently available pair and exact registered carpet in that Tower 1 booklet.
- Way2Paisa's October 16 generic project market feed had incorrectly stored each quoted **TOTAL marketed area as `inventory.carpet_area_sqft`**, as if it were legal RERA carpet. This is substantive buyer-facing area mislabelling, not mere price-source disagreement.
- Archived exactly **six** formerly active rows (without deleting or changing original unit `price`, `source_url`, `last_verified`, `carpet_area_sqft`):
  | Old marketed configuration | Old area stored as carpet (sq.ft) | Historic total marketed price (₹Cr) | Reason |
  | --- | ---: | ---: | --- |
  | 2BHK | 661 | 2.21 | Official legal carpet 625 not 661 |
  | 3BHK | 848 | 2.84 | Official legal carpet 812 or 809, differing by flat |
  | Jodi 1+2 | 1072 | 3.59 | Official legal combined carpet 1037, extra 35 |
  | Jodi 1+3 | 1260 | 4.22 | Official legal combined carpet 1222, extra 38 |
  | Jodi 1+3 | 1328 | 4.44 | No reliably mapped pair/registered carpet |
  | Jodi 3+3 | 1707 | 5.71 | Official legal combined carpet 1633, extra 74 |
- Preserved **three** older indicative individual 1/2BHK market price rows **unchanged**, at **1BHK407 sqft ₹1.36Cr**, **1BHK428 ₹1.43Cr**, **2BHK638 ₹2.13Cr**. These are *not* currently promoter-allocated numbered flats; exact RERA carpet of those specific remaining market examples also still needs validation against correct wing and legal sale status.
- Recomputed customer-facing project structured min/max price **₹1.36–2.13Cr**, marketed sample area **407–638sqft**, configuration fallback `1, 2 & 3 BHK`; project description separately explains 3BHK and primary-developer Jodi marketing, current prices on request. Developer brochure includes **Catalyst Trusteeship Limited project charge** disclosure; legal charge, NOC and flat release require lawyer verification. No categorical claim Jodi is prohibited, since developer booklet **does** offer Jodi floor plan concepts.
- Added `project_sources.field_name=chandak_highscape_1a_skyline_official_total_vs_rera_carpet_jodi_20261201`.
- Production direct live browser **HTTP200 x-nextjs-cache HIT ETag `klihgfy3gh1tuf`**, title *Chandak Highscape City 1A Chembur | ₹1.36 Cr+*, starting price **₹1.36Cr+**, detail carpet **407–638 sq.ft**, priced configurations **1BHK | 2BHK**, no old **3+3 Jodi** or **407–1707** gross-area price range. **Known UI limitation:** the project detail derives its configuration chips from active priced stock, so the currently marketed 3 BHK / Jodi layouts described in the first-party brochure are not listed as priced configurations when no active quote is verified. The description contains them and prices must be requested.

## 2. Ace Parkside, Kasarvadavali, Thane: 180° Life is same project alias, and market prices conflict
- Published project `ace-parkside-thane`, id `a833b83a-2172-41de-a8b0-9487af654a0e`, MahaRERA **P51700052890**, developer-marketed as Ace Parkside / Codename 180° Life. Verified original developer site https://www.acerealty.co.in/ace-parkside.html , and branded developer brochure https://housing-is-01.s3.amazonaws.com/6a32315a/26e088616105f307c48b387f16c2b965/original.pdf (developer's own identity listed in the original brochure; project registered as Ace Parkside). Registry-derived legal filing https://reragenie.com/p/ace-parkside-kasarvadavali-39uri730/ identifies **AARTI ESTATES** as the legally registered promoter, while ACE Realty is public brand. Do not silently identify ACE Realty as legal promoter in contracts.
- October 13 imported market quotes used the identical alias source `https://housiey.com/projects/ace-180-life`. The project-specific page says last updated **6 October 2026** and gives different all-inclusive **size-matched** costs. Because the site update predates the database snapshot, **the mismatch does NOT prove a later price rise**. It does mean current listed generic prices cannot be independently authenticated without a real promoter offer.
- Contradictions:
  | Config and area | Stored Oct13 quote | Project page revised guide as of Oct6 |
  | --- | ---: | ---: |
  | 1BHK 466sq.ft | ₹0.71Cr | ₹0.75Cr |
  | 1BHK 471sq.ft | ₹0.71Cr | ₹0.75Cr |
  | 2BHK 594sq.ft | ₹0.94Cr | ₹1.05Cr |
  | 2BHK 653sq.ft | ₹1.02Cr | ₹1.14Cr |
  | 2BHK 662sq.ft | ₹1.02Cr | ₹1.14Cr |
- Archived these **five conflicting quote rows**, preserving all historic prices, sizes, sources and imported dates, without repricing to other portal's amounts. Retained old **1BHK430sq.ft ₹65L and 1BHK437sq.ft ₹65L** indicative examples, with explicit availability confirmation; secondary project page quotes ₹64L for those same types, which is not sufficient to disprove a slightly higher marketing price. No currently available numbered promoter flat yet verified.
- Published project remains **active/verified**, `min_price=max_price=0.65`, `min_carpet_sqft=430,max_carpet_sqft=437`, `bhk_original='1 & 2 BHK'` description notes marketed 2BHK **price on request**, source corrected to first-party and independently derived promoter identity. No extra project or duplicate alias created. RERA filing as of May 2026 545 total, 161 booked/384 unsold is **NOT a live free-sale inventory allocation**.
- Added `project_sources.field_name=ace_parkside_oct2026_alias_primary_vs_1bhk2bhk_price_inconsistency_20261201`.
- Initial direct live page **HTTP200 x-nextjs-cache STALE ETag `6zdhxcr7ks1qjs`**, still displayed **430–662sq.ft**, old broad area even though the DB now has only two priced 1BHK rows. Search pages HTTP200. Need natural ISR refresh confirmation; do NOT claim Ace detail fully refreshed at this point.

## 3. Additional projects inspected but left unchanged
- **MICL Aaradhya Parkwood Phase 1, Mira Road**, RERA P51700046758. Developer https://www.micl.com/project/aaradhya-parkwood/ markets 1 & 2 BHK; independent project-specific guide https://housiey.com/projects/micl-aaradhya-parkwood dated 24 Nov 2026 continues to show all-inclusive 1/2/2.5BHK and Jodi marketing formats with market price figures matching many of the existing historic rows. Exact joining approval and units unverified. No unsupported uniform archival; prices untouched.
- **Tejukaya/Tribeca The Edge Parel**, P51900032613, official https://www.tribecadevelopers.com/residential-project-in-mumbai/thedge-mumbai/ confirms registration and project; no proof the presently listed October unit 800sqft ₹4.4Cr has become unavailable. No change.
- **Navkar Shatrunjay**, RERA PR1180002500288, its official developer page itself says 'Jodi flats'; do not automatically suppress mixed configurations without reviewing first-party pairing plans.
- **Arkade Tardeo redevelopment**, 23Nov2026 stock-exchange issuer announcement reports land/development proposal and projected ₹1,500Cr GDV; no registered saleable current project/flat and no evidence-backed unit inventory to publish. Do not invent priced public listing.

## 4. Final SQL counts
- **1,909** total projects; **683** published, **1,226** private.
- Mumbai/MMR **487** published, **1,142** private.
- Active published Mumbai/MMR priced inventory **1,631** (prior **1,642**; exactly **six Chandak + five Ace = eleven** historical rows archived).
- Active inventory on private Mumbai/MMR **0**.
- Published Mumbai/MMR zero active priced inventory **18**; missing approved hero image **13**; zero-stock numeric fallback leakage **0**.
- Two new auditable `project_sources` rows, 2 published projects corrected, **zero** new public/private projects; 0 published projects removed, no retained quote modified or new quote invented.
- Live production sitemap `https://www.way2paisa.in/sitemap.xml` was HTTP200 with **683** project URLs. Chandak detail fresh; Ace detail initially stale.
- **No GoDaddy redeploy, no emails and no third-party portal branding added to consumer descriptions**.

## 5. Next actions
1. Recheck Ace Parkside detail until no old **430–662sqft** area remains (DB already at **430–437sqft** priced samples), without a blind GoDaddy redeploy.
2. For Chandak, seek exact RERA carpet + floor/flat + approved current Jodi paired-flat release; generic market TOTAL not a legal RERA carpet figure. Could improve UI later to distinguish marketed all BHK types from the inventory-derived active price chips; not a reason to add false 3BHK pricing.
3. Publish newly registered projects only after promoter-issued currently saleable named apartment, complete dated cost, legal registration, precise map and genuine use-authorized phase images. Most recent private launches still have none.


## Same-cycle final production and private publication-readiness verification
- Direct production HTTP200 recheck for **Ace Parkside**: Next.js x-nextjs-cache HIT, new ETag `y797t7s2cv1spe`, title *Ace Parkside Thane | ₹65 Lakh+*, **Carpet Area 430–437 sq.ft**, no obsolete 430–662 area, and updated public description identifies registered legal promoter Aarti Estates separately from marketing ACE Realty. The initial stale detail issue is **resolved naturally without a GoDaddy deployment**.
- **Chandak Highscape City 1A** direct HTTP200 cache HIT ETag `klihgfy3gh1tuf`, project shows **₹1.36Cr+** and price examples **1 BHK | 2 BHK / 407–638 sq.ft** with original developer brochure's statutory RERA-versus-total-area explanation, no active Jodi priced as carpet. Historical 3BHK and Jodi marketing remains described only, with live unit price on request.
- Production sitemap still contains **683** project URLs, all originally published projects intact.
- SQL private-publication gate across **1,142** Mumbai/MMR private projects: **0** with active inventoried stock, **1** with active approved media records, **0** with both approved media and a November 2026 priced archived research row, **0** with approved media and active stock.
- The **one approved-media private record** is **Prestige Ocean Towers - North**, slug `prestige-ocean-towers-prestige-group-marine-lines-south-mumbai`, RERA P51900053993, which is *explicitly an existing quarantined duplicate tower alias*, with prior registered master record elsewhere, old price rows inactive and no promoter-issued unique North-tower stock. It must **not** be interpreted as a publishable new project or automatically activated. Do not suppress its source history or steal its media to create duplicated public inventory.
- Final catalogue counts verified: **1,909 total projects, 683 published, 1,226 private**; **487 published Mumbai/MMR**, **1,142 private Mumbai/MMR**, **1,631 active published Mumbai/MMR price samples**, **18 published Mumbai/MMR no active stock**, **13 missing hero**, zero zero-stock numeric price/area fallbacks. Exactly **11** source-inconsistent or area-mislabelled historic price rows archived this cycle, two source audits, no newly published project or deleted existing project; none of the price amounts in retained active rows changed.
