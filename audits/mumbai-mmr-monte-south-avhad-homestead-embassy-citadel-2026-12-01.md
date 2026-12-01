# Way2Paisa — Mumbai/MMR December 1, 2026 continuation audit
**Working database:** Supabase `dqoxrsywknsgkxrdrxep`
**Published website:** https://www.way2paisa.in
**Work conducted:** 1 December 2026 IST.
**Safety controls:** No new public project without currently verified free-sale numbered promoter unit and approved genuine images. No developer emails, no GoDaddy redeployment, no modifications to retained unit selling prices, no existing published project unpublished. All competitor property website details kept in internal audit only, not in customer-facing text.

## 1. Monte South Byculla: master project RERA registration completeness + OC segregation
- Project `monte-south-adani-realty-marathon-group-byculla-west`, id `5a2fd48b-95bf-4efd-9e46-6596d53dce9b`, **published unchanged**.
- Earlier public record had only one project registration **P51800001585**, valid but incomplete for the full joint-venture project. Adani Realty primary https://www.adanirealty.com/residential-projects/mumbai/monte-south lists P51800001585, project-wide starting ₹3.33Cr inclusive taxes and general 2/2.5/3/3.5 BHK apartment carpet categories.
- Original joint-venture project https://www.montesouth.in/ explicitly lists **seven** project registrations **P51800001681, P51800001585, P51900001346, P51800002818, P51900033347, P51900048944, P51900049688**, not to be conflated with extra/differing third-party phase ids. Verified original site names Adani Realty + Marathon Group, 4 proposed 64-storey towers, 3 launched, **Tower A OC received up to floor 64 and Tower B up to floor 45** (no blanket completion inference). Website markets *Ready 3 BHK from ₹5.69Cr*, separate from Adani project-wide ₹3.33Cr inclusive-tax headline.
- Corrected master `rera_number` to seven verified joint-venture refs; updated project description with tower/floor-specific OC disclosures and the difference between current project-wide marketing and unit-specific availability; updated first-party detail/RERA source URL and `data_quality_flags`, `price_original`, `source_name`, `source_type`. Did not assign any old priced flat to a specific tower or claim it has OC.
- **Preserved all sixteen active historical October 11 2026 independent project-specific 2/2.5/3/3.5BHK indicative price rows ₹3.71–8.53Cr without repricing or stock change.** The generic secondary source price guide was last updated 3 September 2026 and does not provide a current promoter-numbered free-sale apartment per phase, so each quote retains *Confirm Availability* caveat.
- Added `project_sources.field_name=monte_south_1dec26_official_7_registered_phases_tower_oc_inventory_gate`.
- Production direct Firecrawl browser GET **HTTP200 x-nextjs-cache HIT ETag 82b3scnywc1uhz**, contains all seven RERA refs and original ₹3.71Cr starting indicative quote.

## 2. Avhad Homestead Mahim: no duplicate; enriched ONE existing private candidate
- Searching precise MahaRERA **PR1170002601379** located an existing inactive/never-verified `public.projects` row ID `1194aa3d-b9b3-44c7-a6ff-71a602016303`, old name *Hrub Avhad Homestead*, slug `hrub-avhad-homestead-mahim`. Found existing `public.developers` Avhad Group id `b6ac0358-b966-4e78-96c9-14b15a6a4efe`. Therefore **NO new project or duplicate developer created**.
- Avhad Group first-party https://avhadgroup.com/avhad-homestead/ explicitly identifies ongoing *Avhad Homestead, Mahim West*, market 1 and 2 BHK, marketed **1BHK 455sqft** RERA carpet class and **2BHK 721/724sqft** carpet classes, official project registration **PR1170002601379**, promoter website possession **December 2029**. No available numbered flat, date-stamped all-inclusive price or proof of licensed images.
- Registry-derived https://reragenie.com/p/avhad-homestead-mahim-tyyvdbhs/ identifies legal promoter as **Hrub Infra Projects Private Limited**, distinct from publicly marketing **Avhad Group**; original MahaRERA detailed developer legal identity and promoter sale releases need independent confirmation. Some regulator-derived sources suggest April2030 adjusted schedule from earlier Dec2029; no legal final possession asserted on customer pages. Developer site did not publish complete price.
- Linked existing active Avhad developer record, normalized private project name to **Avhad Homestead — Mahim West** while **preserving original project slug/UUID/RERA** and leaving active=false, verified=false, no hero, no media, no numeric price/stock or invented coordinates. Wrote first-party layout and market identity description, documentary research and explicit legal promoter/completion caveats in enrichment fields. `carpet_area_original` has indicative marketed 1/2BHK layouts but no claim live available stock.
- Added `project_sources.field_name=avhad_homestead_official_plan_rera_existing_candidate_enrichment_20261201`.
- Production URL https://www.way2paisa.in/projects/hrub-avhad-homestead-mahim correctly returned **HTTP404** for private project.

## 3. Embassy Citadel Worli: current first-party company press release supersedes older residence count
- Existing published ID `38ceb360-6234-4b88-8514-7994601a8af9`, slug `embassy-citadel-embassy-worli`, RERA **PR1170002501931**.
- Previous marketing description said **316 residences**. Listed-company primary source dated **1 Dec 2026**, official NSE filing https://nsearchives.nseindia.com/corporate/EMBDL_01122026094100_EDL_Press_Release_01122026.pdf, now describes **278 residences in 3/4/5-bedroom configurations, separately mentioning two exclusive triplex mansion homes**, ~300-metre approved **G+81** tower, ~120,000sqft seven-floor amenities, ~₹1,600Cr sales *since March 2026 launch*, ~₹8,800Cr estimated overall GDV.
- The new **278** replaces old **316** count in public `description`; avoid claiming that triplex mansion homes are definitely outside 278, as company phrasing does not disambiguate. Aggregate cumulative sales are NOT a current saleable stock or unit pricing report.
- Updated published description, `bhk_original='3, 4 & 5 BHK; triplex mansions marketed separately'`, SEO description and internal flags. **Retained original active ₹14Cr / 1,884sqft indicative 3BHK independent channel price record unchanged**; it has not been refreshed as an identified promoter-released current flat. Neither source updates this specific offered apartment; verify seller allocation independently.
- Added `project_sources.field_name=embassy_citadel_20261201_issuer_278_vs_outdated_316_residence_count`.
- First production direct-browser GET **HTTP200 x-nextjs-cache STALE ETag alrgpya3vc1ql8** still showed **316 residences** due to Next.js cached prior HTML, despite corrected database. This is a pending ISR refresh, not an unsuccessful SQL write; do not claim live updated until fresh check confirms.

## 4. Missing hero blocker verified across all 13 existing published Mumbai/MMR listings
Read-only joined public `projects` to `project_media` for every published Mumbai/MMR project where `hero_image_url is null`: **all 13 have ZERO active media and ZERO approved media assets**. This confirms no already-licensed database asset can simply be promoted to hero. List includes Godrej Bliss, Lodha Bellavista, Casa Evergreen, Casa Foresta, Casa Olivia, Lodha Signet offices by location, Marathon Nexzone Nirvana, Marathon Zaver Arcade, Sunset Gardens, Dosti Willow, etc. No wrong-phase/other-project image substitution, developer outreach, or unlicensed media import. The 13 remain missing until genuine permissioned project-specific images are acquired.

## 5. Current project catalogue verified via Supabase
- Total projects **1,908**
- Published **683**, private **1,225**
- Published Mumbai/MMR **487**, private Mumbai/MMR **1,141**
- Active published Mumbai/MMR unit-price rows **1,646**; private Mumbai/MMR active inventory **zero**.
- Published Mumbai/MMR with zero active inventory **18**.
- Published Mumbai/MMR with missing hero **13**, all have **0 approved active media**.
- Zero-stock Mumbai/MMR listings retaining misleading structured price/area or numeric area fallback **0**.
- **3** new project source/audit records for 2 published project description/registration reconciliations and 1 private project enrichment.
- **Zero** new public projects, **zero** private projects created, **zero** sales prices/quoted inventory changed, **zero** public projects deactivated, **zero** emails, **zero** GoDaddy deployment.

## Next
- Recheck Embassy Citadel individual project page so cached 316 -> latest 278.
- Continue official issuer and promoter real estate launches and verify exact current numbered flat legal carpet/complete price/phase/media rights. Do not turn broad marketing headlines, RERA unit counts or developer logos into invented saleable inventory.
- When sourcing imagery for 13 published projects, find exact phase-specific images with documented reuse permission rather than copy from unrelated phases/projects.


## Final same-day production follow-up
- Direct browser after first Embassy database update returned HTTP200 cache HIT ETag `phbk4q5zzn1t9g`; publicly visible description showed **278 residences** from December 1 issuer filing, but also included an *historical comparison* naming old 316 count. For customer clarity, a second database DML update **removed the historical 316 reference from the public description only**, while keeping the old 316 comparison in internal `data_quality_flags` and project audit. SQL verification shows the DB description now contains **278 residences** and no **316 residences**, published project remains active and one old ₹14Cr indicative unit unchanged. A Firecrawl page scrape before the second ISR refresh still showed intermediate cached copy with both counts; it must not be declared fully cache-verified until subsequent live HTML omits 316.
- Monte South direct production HTML HTTP200 cache HIT already includes all seven RERA registrations and unchanged ₹3.71Cr starting sample.
- Avhad Homestead private URL returns expected HTTP404.
- 1 Dec production sitemap returns **683** public /projects/ URLs, total published project count **683**.
