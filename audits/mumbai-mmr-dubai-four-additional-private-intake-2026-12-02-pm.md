# Way2Paisa — Mumbai/MMR + Dubai expansion, afternoon continuation
**Date:** 2 December 2026 (Asia/Kolkata)
**User instruction:** Continue autonomously, building on 2 Dec six-project intake across Mumbai/MMR and Dubai.
**Database:** Supabase project `dqoxrsywknsgkxrdrxep`
**Production:** https://www.way2paisa.in
**Public catalogue safety rules:** Never invent available numbered apartments, available offices, a buyer's all-in price or an official DLD number; preserve old prices, no unauthorised project media or other portal logos on customer-facing pages. Do not email developers or redeploy GoDaddy.

## 1. What was actually completed
**Four genuinely new private project research records** were added after unique project/RERA checks: **two Mumbai/MMR, two Dubai**. Each record has a source note, legal/promoter distinction, and explicit publication blockers. No new public catalogue project this cycle; new private records cannot appear on customer site until live inventory and genuine approved photography are verified.

### Mumbai/MMR addition A — Shiv Vatika, Kalyan Umbarde
- New private slug: `shiv-vatika-umbarde-kalyan`
- **RERA: PR1330002602704**, registration **9 Nov 2026**.
- Legal registered promoter: **Sky Heights Infrastructure Private Limited**, created as a new **inactive legal developer reference**, not a public marketing brand guess.
- Source: https://askrera.com/projects/shiv-vatika-pr1330002602704/ , registry-linked government detail https://maharerait.maharashtra.gov.in/projects/project-details/PR1330002602704
- Filed type residential group housing, Kalyan Umbarde, 10 proposed floors, **98 total registered units including 17 landowner allocations**. Original proposed completion **Dec 2030**. 0 sold at *filing* is a static historical regulatory snapshot, NOT proof that 81 units are currently for sale. Exact current released flat number, legal area and promoter all-in cost lacking; no public numerical price, site geocoordinates, images or inventory.
- Kept private with `category=apartment`.

### Mumbai/MMR addition B — Godrej Downtown Avenue Phase 9, Majiwada Thane
- New private slug: `godrej-downtown-avenue-phase-9-commercial-thane`
- **RERA: PC1331012602792**, registration **19 Nov 2026**.
- Registered legal promoter **Godrej Housing Projects Private Limited**, separately created inactive developer identity. The **PC** registry denotes a **commercial** project (do not misclassify as residential or assume every unit is an office).
- Source: https://askrera.com/projects/godrej-downtown-avenue-phase-9-pc1331012602792/ , linked original government https://maharerait.maharashtra.gov.in/projects/project-details/PC1331012602792
- Registered one 4-storey commercial building, **48 total units**, proposed completion **Dec 2033**. Current commercial category office vs retail shop, each unit legal area and whether available must be established from original sanctioned project and promoter release. **Set `category=other`** pending confirmed office/retail use rather than falsely labeling BHK or office. No price or public image invented.
- Kept private.

### Dubai addition C — Izel by Zoya, Dubai Land Residence Complex
- New private slug: `izel-by-zoya-dlrc-dubai`
- First-party site **https://www.zoyadevelopments.ae/izel-by-zoya/** (HTTP200 on 2Dec2026) confirms **fully furnished studios, one- and two-bedroom residences** in DLRC. Original brochure and original floor plans publicly downloadable; **downloads alone are not a license for agent-site commercial reproduction**.
- Linked existing `Dubai Land Residence Complex` location, created a new **inactive** `Zoya Developments UAE` developer reference with company original website.
- No official DLD project registration or individual now-saleable unit/price/handover extracted. `rera_number=NULL`, structured AED prices null, images null; leave private for current dated developer sales-sheet verification.
- Distinct brand from earlier private Dubai candidate `Soréi by Zoya` or other Zoya projects. No duplicate of matching project name.

### Dubai addition D — Lilac at DAMAC Hills
- New private slug: `damac-hills-lilac-apartments-townhouses`
- First-party developer site **https://www.damacproperties.com/en/communities/damac-hills-community/projects/damac-lilac/** (HTTP200) explicitly confirms **studio and 1BR apartments, and 2- and 3-bedroom townhouses** in **DAMAC Hills, not DAMAC Hills 2**.
- DAMAC primary project advertises project-wide **AED 724,000*** promotional headline; **not a current named flat binding price and definitely not proved for a townhouse**. Stored only as documentary `price_original`. No published structured AED price or available stock.
- Linked existing active DAMAC Properties developer; location left null because DAMAC Hills 2 is NOT same place and no precise DAMAC Hills location currently in lookup. Exact DLD registered phase/tower, live unit type, internal area, full cost and photo permission pending.
- Kept private. Category provisional apartment; description explicitly separates townhouse product.

## 2. Duplicate and out-of-area filters
- Existing published Dubai: **Emaar Salva at The Heights (DLD 4240)** and **Emaar Serro 2 (DLD 4238)**; no repeat project added. Generic private aliases for these already exist; do not count them as new.
- Existing Dubai `Shahrukhz by Danube` (DLD 4166) and separately `Shahrukhz Residences by Danube` (DLD 4548) are distinct legal projects; do not merge/duplicate.
- Previous 2 Dec wave already created Avhad Millate, H. Rishabraj Aranya and Amrut Greens; they remained unchanged.
- `Kalpataru Aurevia Tower 5` is **Pune**, not MMR, excluded on an earlier source cross-check; no out-of-area project added.
- Prior private Sobha Horizon does not automatically share DLD certificate or released unit stock with other Sobha The Woods buildings.

## 3. Exact Supabase write and verify
- New inactive legal developer profiles: **3** (Sky Heights Infrastructure Private Limited; Godrej Housing Projects Private Limited; Zoya Developments UAE).
- New private `projects` **4**, each `active=false, verified=false, min_price=NULL, hero_image_url=NULL`, and no live `inventory`. Each received one `project_sources` dated verified research note with `field_name=new_project_source_crosscheck_20261202_pm`.
- Final SQL project counts: **1,919 total**, **683 published**, **1,236 private**.
- Mumbai/MMR **487 published**, **1,147 private**; Dubai **196 published**, **78 private**.
- Active published MMR indicative quoted inventory **1,630**; active published Dubai inventory **690**; **0** active inventory on private MMR and Dubai projects. 18 public MMR projects zero-stock, 13 missing hero.
- No current selling price changed, no existing public project unpublished, no status-only full release, no existing developer emails or server deployment.

## 4. Live site verification
Direct read-only production browser checks 2Dec2026:
- `https://www.way2paisa.in/sitemap.xml` HTTP **200**, **683** `/projects/` URLs, unchanged. Next.js cache returned STALE, but number matches SQL published.
- `https://www.way2paisa.in/properties?market=Mumbai` HTTP **200** and `...market=Dubai` HTTP **200**.
- Every new project's private detail page returned **HTTP404**:
  - https://www.way2paisa.in/projects/shiv-vatika-umbarde-kalyan
  - https://www.way2paisa.in/projects/godrej-downtown-avenue-phase-9-commercial-thane
  - https://www.way2paisa.in/projects/izel-by-zoya-dlrc-dubai
  - https://www.way2paisa.in/projects/damac-hills-lilac-apartments-townhouses

## 5. Publication requirements, not bypassed
1. **MahaRERA**: original current certificate and promoter-issued named free-sale/authorized resale flat or commercial unit, legal sale area and complete written INR fees, then genuine permitted phase images (no stock photo), confirmed geolocation.
2. **Dubai**: verify current DLD distinct project and released apartment/townhome number, registered area, signed SPA AED total, fees and delivery date, full developer approval to reuse media. Do not infer DLD project ID from a brand name or developer CDN image.
3. Publish transactionally only once `active=true, verified=true, enrichment_status=complete` and active price/stock and project media proof all align; recheck published sitemap and HTTP200 page to assert new live project.
