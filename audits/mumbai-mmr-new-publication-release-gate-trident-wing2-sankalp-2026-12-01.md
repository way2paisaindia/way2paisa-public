# Way2Paisa | Requested new-project publication — evidence-backed release check
**Date/time:** 1 December 2026, around 17:10–17:35 IST
**Production:** https://www.way2paisa.in
**Supabase:** `dqoxrsywknsgkxrdrxep`
**User direction:** Continue autonomously and **publish new projects**; prioritize Mumbai/MMR; do not send emails to developers; no GoDaddy redeploy; no inaccurate stock/prices/permissionless images; no competing portal brand/logos on consumer website.

## Executive result
**New full catalogue projects publicly published: 0.** No private candidate assessed met the complete buyer-safe publication threshold for (a) a *currently seller/ promoter-authorized, identified saleable apartment or plot* with configuration, registered carpet/plot identity and dated full cost and (b) genuine project imagery with clear commercial use authorization. **Do not turn RERA total/not-booked counts or developer-wide starting headlines into supposedly current unit inventory.** The production site deliberately requires `projects.active=true AND projects.verified=true AND projects.enrichment_status='complete'` on both cards and detail pages. Changing status flags merely to hit the requested published count would mislabel a real release blocker and risk user trust and regulatory/non-permitted advertising.

This cycle made three useful, verifiable prepublication changes: (1) corrected legal promoter for Sankalp Meadows, (2) recovered H. Rishabraj's live Trident source and developer-marketed BHK mix and staged a newly discovered project-labelled image **INACTIVE**, and (3) documented the officially registered Godrej Reserve Wing 2's missing phase-specific sale offer and photo permissions. No existing projects/prices/statuses were changed publicly.

## 1. Sankalp Meadows — correct legal developer, keep private
- Private project id `c2ac31e6-dbcc-4eed-a7e1-8a17bac43133`, `sankalp-meadows-nadhal-khalapur`, registered **P52000077315**.
- Developer marketing first party https://www.riyasatinfra.com/projects/navi-mumbai/ongoing/sankalp-meadows labels 13-acre mixed plotted residential/commercial township at Nadhal Khalapur and explicitly identifies P52000077315.
- Separate RERA-derived legal filing https://reragenie.com/p/sankalp-meadows-village-nadhal-8ybq8xr4/ and independently published housing project listing https://housing.com/in/buy/projects/page/328651-new-sankalp-meadows-by-new-path-developers-llp-in-nadhal identify the actual legal registered promoter **NEW PATH DEVELOPERS LLP**, NOT marketing entity Riyasat Infra Developers Pvt Ltd.
- Created one *inactive* legal `developers` record `new-path-developers-llp` and corrected private project `developer_id` from Riyasat to New Path; description clarifies both roles. **The Riyasat Sankalp (P52000054353)** is a distinct township, not the same phase or promoter, and was not altered. No public project or original advertised asking price changed.
- Confirmed official Riyasat project page **does not show an identified available numbered plot, authorized seller/title or complete dated cost**; historic resale adverts even for plot 301 lack title and seller mandate. No commercial photo-use grant inferred from the developer gallery copyright notice.
- Saved `project_sources` `sankalp_meadows_legal_promoter_vs_marketing_brand_20261201`. Stays private.

## 2. H. Rishabraj Trident — recover current first-party source and stage image, NOT full release
- Private project id `cd0fe1b1-9d93-4d69-bae7-187e3c3a6170`, slug `h-rishabraj-trident`, Juhu MahaRERA **P51800053505**, August 2028 developer marketing possession.
- Old official URL `https://www.hrishabraj.com/projects/trident` now **HTTP404**. The *current* original corporate site **without www** `https://hrishabraj.com/projects` returned HTTP200, visibly lists **Trident — ONGOING, JUHU, POSSESSION AUGUST 2028, 2, 3 & 4 BHK Luxury Residences**; 2 BHK now included in developer-marketed mix rather than previous 3/4BHK-only old page.
- Updated only the private `overview_source_url`, `details_source_url`, BHK fallback, description, source and enrichment blocker to the working current first party. **DO NOT revive historic 2 BHK 629sqft ₹4.35Cr** or other third-party 3/4BHK ₹8.63Cr/12.67Cr conflicting old quotes: current promoter has not identified a currently saleable numbered flat and price.
- Developer's current live portfolio contains `https://hrishabraj.com/curated/Trident.jpg` as a labelled image. Inserted **one new inactive** `project_media` gallery research candidate `source_url=https://hrishabraj.com/projects`, `active=false`, with `license_status=firstparty_dev_curated_trident_research_only__thirdparty_public_commercial_reuse_not_authorized`. Its uniqueness and actual resale-site rights are not demonstrated. Existing three legacy Wix firstparty assets left unchanged (hero + two gallery); source old subdomain is currently unavailable. **No consumer photo added**.
- Saved source `trident_20261201_recovered_live_corporate_portfolio_2_3_4_and_curated_image`; project stays private.

## 3. Godrej Reserve Wing 2 Kandivali East — separate registered phase, master-project prices not Wing 2 stock
- Private id `3e1db067-706d-4f80-a87c-7084263071eb`, `godrej-reserve-wing-2-kandivali-east`, separate Wing 2 MahaRERA **P51800079457**.
- Official https://www.godrejproperties.com/mumbai/residential/godrej-reserve returned HTTP200 and explicitly lists Wing 2 P51800079457 among five registered wings, marketed **3/4 BHK**. Godrej website general master starting **3BHK ₹5.94Cr+** and **4BHK ₹8.69Cr+** is *project-wide*, **excludes GST, AMC, IFMS and other charges**, and not priced or assigned to any currently free-sale Wing2 flat. Neither promoter's current Wing2 floor/flat availability nor full written cost has been disclosed publicly.
- Existing private unit *area research* 3BHK ~1369.82/1378.32 and 4BHK ~1850.10 sqft is correctly **inactive and price-null**. Keep it so, don't invent approved sale stock.
- Four existing active developer-provenance images are **shared master Godrej Reserve development artwork**, not Wing2-exclusive photos and not established as commercially licensed for this third-party agent. The Godrej public **Product Kit download** itself does not establish third-party resale marketing usage rights.
- Updated private `enrichment_status/enrichment_notes/data_quality_flags`; source note `godrej_reserve_wing2_20261201_official_phase_vs_master_price_and_media_rights`. Do not turn master asking price into Wing2 unit prices.
- Other already-published wings and the quarantined umbrella parent were left untouched.

## 4. Additional direct first-party publication-source checks
- **Mesacon Harmony Andheri West**, PM1180002501896: https://mesacongroup.com/project/mesacon-harmony/ first-party live HTTP200 confirms 2/3/4BHK and mixed use, but no current numbered flat cost. Only two distinct genuine exterior render candidates were staged inactive earlier and no permission for public agent gallery use. Ten historic indicative unit quotes ₹2.59–10.41Cr remain inactive; do not activate.
- **Buildarch Sakura Dadar West**, P51900055573: https://www.sakurabybuildarch.com/ live HTTP200 shows first-party 2/3/4BHK floor-plan images and one GIF promotional animation, but no current sold/unbooked flat price aligned to the regulator-derived flats 1302,1403,1701,1702,1901. Historic 1BHK436 ₹2.41Cr was a separate unverified source, not a current listed sale flat. Floor plans cannot be repurposed as distinct project photographs, commercial reuse rights unverified.
- **H. Rishabraj Trident** live portfolio and exact new image URL rechecked as above; does not itself supply a current promoter-issued available 2BHK or 3/4BHK price.
- **Riyasat Bliss Khalapur**, P52000079379: https://www.riyasatinfra.com/projects/navi-mumbai/ongoing/riyasat-bliss continues to market an active plotted community with authentic imagery, but no available numbered plot-price-title release, and older RERA-derived summaries report two complaints. A separate portal quotes from ₹75L project-wide without registered title/actual plot allocation; do not treat as current officially offered available plot.

## 5. Publication alternatives checked
- Way2Paisa code `app/lib/public-projects.js` and `app/projects/[slug]/page.js` filters strictly to `active=true, verified=true, enrichment_status='complete'`. **No silent bypass permitted.**
- Database `public.project_interest_previews` has **24** prelaunch/enquiry-only research teaser records, but they are all **inactive** and current public property UI source files do **not** consume this table. Toggling those records would NOT publish them; to make an honest public *enquiry-only coming-soon* discovery stream would require a **code change and GoDaddy redeployment** which was explicitly avoided this cycle. Do not claim that prelaunch previews are currently live.
- External publicly downloadable marketing images or brochures are **not proof of reusable commercial asset rights**. Channel-partner contracts can require approved collateral/consent. Do not treat "first party URL" as a licence automatically.

## 6. Final current-turn SQL and production verification
- Total projects **1,909**; existing published **683**, private **1,226**. Published Mumbai/MMR **487** and private Mumbai/MMR **1,142**.
- Active quoted published Mumbai/MMR inventory **1,631**; active inventory on private Mumbai/MMR **zero**; published Mumbai/MMR with zero active stock **18**; missing approved hero **13**.
- **Three project_sources audit notes**, **one** new inactive legal developer identity, **three** private project records enriched, **one** new inactive first-party Trident photo research candidate. No projects newly created, none activated or deactivated, and **no new sale-price rows**.
- Production verification direct HTTP checks: private Godrej Reserve Wing2 `/projects/godrej-reserve-wing-2-kandivali-east` **404**; private Trident `/projects/h-rishabraj-trident` **404**; private Sankalp Meadows `/projects/sankalp-meadows-nadhal-khalapur` **404**, as expected.
- Public sitemap `https://www.way2paisa.in/sitemap.xml` returned HTTP200 with **683** `/projects/` URLs; public Mumbai property search HTTP200. No GoDaddy deploy, no developer email, no unauthorised public photo.

## Exact promotion prerequisites (not yet satisfied)
- **Godrej Reserve Wing2:** promoter-validated Wing2 flat number/registered carpet, currently released status and full date-stamped total price, plus approved uses of first-party shared development images.
- **Trident Juhu:** verified promoter-free-sale flat(s) including specifically registered 2BHK if marketed, final price and occupancy/possession legal dates; distinct rights-cleared project hero plus gallery and correction/permission for newly located image.
- **Mesacon Harmony:** current promoter-issued numbered apartment cost sheet, legal mixed residential-retail scope, at least 3 distinct genuinely attributable project photo assets with permission.
- **Buildarch Sakura:** legal flat type, seller allocation and dated cost to match RERA-unsold flat numbers; genuine distinct gallery permissions beyond floor-plan diagrams.
- **Riyasat/Sankalp plotted developments:** approved numbered plot, exact current seller rights/title/mandate, plot size, fully inclusive present price, compliance/complaint/infrastructure checks and commercial photo rights.

**Next actual publication:** Once all gates for any one project are met, issue a guarded transaction to activate only verified unit inventory and publisher-complete project, read it from the live site and sitemap, and log publication count. Do not claim a live project until the site responds HTTP200 as a published listing.
