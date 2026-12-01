# Way2Paisa — Mumbai/MMR continuation audit
**Work cycle:** 30 November 2026; production verification completed 1 December 2026 IST
**Database project:** `dqoxrsywknsgkxrdrxep`
**Production:** https://www.way2paisa.in
**Controls:** No GoDaddy redeploy, developer emails, seller outreach, numerical repricing of retained live inventory, deletion of history, or unlicensed imagery. Continue Mumbai/MMR priority and avoid exposing third-party portal logos or names on customer pages.

## 1. Nine Arcs Santacruz East — older all-inclusive stock materially contradicts promoter starting consideration
- Public project `shapoorji-pallonji-nine-arcs-santacruz-east`, id `d804a935-d5ef-4002-874b-bae115ba816d`, RERA **PR1180002502933**.
- Promoter corporate first-party https://shapoorjirealestate.com/residential/nine-arcs lists starting **₹3.34 Cr** and expressly identifies **2 BHK C-102**. Legal footnote explains this is the **sale consideration only**, with government GST/stamp duty/registration and possession charges additionally payable; **NOT all-inclusive**. No confirmation C-102 currently unbooked or available as of this cycle.
- The same corporate page discloses security/mortgage interests in the project and that required trustee permission/NOC will be provided if applicable. Buyer should verify full legal documents and consent before signing.
- Nine October 16 generic portfolio price rows in Way2Paisa were advertised **₹2.91–₹5.88 Cr ALL-IN** for 2/3BHK 671–1338sqft. In particular **2BHK671 ₹2.91Cr** and **2BHK688 ₹2.98Cr ALL-IN** are below current promoter sales consideration before government charges; inconsistent as a current all-inclusive opening offer. Project-specific independent price guide updated **26 Nov 2026** continues to repeat lower older samples, but no matching currently allocated promoter flat or quoted total cost.
- **Archived exactly nine active portfolio price rows** preserving original `price`, `configuration`, `carpet_area_sqft`, `source_url`, `last_verified`, adding archive reason. Published project remains **active=true**, **verified=true**; no active stock; structured min/max price/carpet cleared; fallback `bhk_original='2 & 3 BHK'`, numeric carpet fallback removed; public SEO/title **Price on Request**, source URL changed to corporate; description distinguishes developer C-102 illustrative asking price from verified currently saleable unit, explains charge exclusions and trustee legal disclosure. No ₹3.34Cr price was falsely converted into a bookable current unit.
- Added internal `project_sources.field_name=nine_arcs_promoter_C102_334cr_base_vs_oct_all_in_291cr_20261130`.
- Production direct browser **1 Dec 2026**: published detail HTTP200 x-nextjs-cache HIT new ETag `5pu1wdp4mq1wdm`, title *Shapoorji Pallonji Nine Arcs Santacruz East | Price on Request*, **Starting Price on request**, full 2/3BHK configuration; old ₹2.91Cr absent. Search card `/properties?market=Mumbai&q=Nine%20Arcs` HTTP200 shows **Price on request**.

## 2. Kaustubh Park 91 Borivali West — first-party exact carpet and property location pin
- Published `kaustubh-park-91-borivali-west`, ID `b205fd43-4fa3-44f1-9e3c-9caf813ad425`, RERA **PR1180002503020**.
- Official https://kaustubhgroup.com/kaustubh-park-91 confirms **1, 2 and 3 BHK** in four wings A/B/C/D, detailed registered floor-plan areas:
  - Wing A 1BHK430; 2BHK541, 558, 635
  - Wing B 1BHK430; 2BHK544, 547, 603
  - Wing C 2BHK604, 680, 681; 3BHK834
  - Wing D 2BHK645, 681, 722; 3BHK873
- One October 2026 active *2BHK546sqft ₹1.92Cr* independent market quote does not match any published **exact** first-party wing RERA carpet; may be a one-sqft rounding artefact but cannot be offered as *exact* registered carpet. **Only that one** inventory row archived; preserved its price, size and source. **Ten** other format/area-matching indicative sample rows retained active **unchanged** with *Confirm Availability* warning, although promoter-numbered flat/price is still not established.
- The official developer *Open in Google Maps* button HTML points to **19.2300278, 72.8453056**, the registered-site-linked place pin. Way2Paisa project was wrongly located at **19.24603505,72.82284345** (roughly kilometres away). Corrected project `latitude`, `longitude`, `google_maps_url` from exact first-party button; original address Chandavarkar Road, Rail Nagar CHSL, Borivali West 400091 retained.
- Replaced noncanonical RERA proof source with exact first-party registration page and updated project description, source, audit flag, carpet schedule and internal price-original note. Independent price guide dated 15 Nov supports general market quote context but does not confirm a saleable numbered unit; it also displays a possible mistyped RERA as `PR1180005203020`, so the correct **developer RERA PR1180002503020** takes precedence. External legal allegations were not independently certified and not represented as verified.
- Added internal evidence note `kaustubh_park91_promoter_precise_map_wing_carpet_vs_old_546_20261130`.
- Production direct browser **1 Dec**: HTTP200 x-nextjs-cache HIT ETag `o8ewy7l9br1qu4`, official new **19.2300278** map coordinates present, former **19.246035** absent, **546 sqft** old example absent. Existing lowest market quote ₹1.54Cr retained, price data for other 10 rows unchanged. Search card HTTP200.

## 3. New Evershine Palazzo Kandivali West — private-only documentary research
- Separate residential/retail MahaRERA **PM1180002602668** identified via two independent sources, no existing project by name/slug/RERA in database before insert.
- Source A: https://www.squareyards.com/evershine-palazzo-kandivali-west-mumbai-npd-347686 calls it **Evershine Palazzo**, Kandivali West, 3/4/5BHK, **114 marketed residential homes** with retail units, advertised **Price on Request**, around **1100–2427sqft** residential layouts, Dec2033 possession. Source B: https://gethorizon.in/projects/evershine-palazzo-poisar-borivali-xvzuh25k is registry-derived, confirms registration PM1180002602668 and a mixed-use entry including joint legal promoter **Evershine Builders Pvt Ltd and Bombay Real Estate Development Company Pvt Ltd**, **156 total units** and Dec2033 proposed completion.
- **Important unresolved discrepancy:** 114 residential marketed count versus 156 total-unit registry-derived count; these may be different unit types, not interchangeable; marketing states **2.6 acres** while the registry-derived source mentions **17,999 sq.m**, inconsistent. Do not present either site area as verified.
- Official https://www.evershinebuilders.com/projectlisting available but does **not yet include a clear Palazzo dedicated developer sales page**. Official government https://maharerait.maharashtra.gov.in/project/view/68111 returned only minimal JavaScript page shell in text extraction; no government source-certified detailed available unit record. No currently numbered free-sale unit, quoted total, registered sale allocation, photo rights or precise developer map pin.
- Created one **inactive developer** `Evershine Builders Private Limited` and one **private inactive/unverified** project `evershine-palazzo-kandivali-west`. No prices, min/max carpet, inventory rows, hero/gallery imagery or coordinates were added. Exact verified registered value present `PM1180002602668`, marketing 3/4/5BHK only qualified as unconfirmed, notes distinguish retail, residential and unit counts; locality linked to existing Kandivali West `locations`.
- Two internal project evidence records `evershine_palazzo_independent_nov2026_residential_mixeduse_20261130` and `evershine_palazzo_registry_derived_156_total_vs_114_marketed_20261130`.
- Production direct browser **1 Dec**: `/projects/evershine-palazzo-kandivali-west` **HTTP404**, so candidate remains hidden from customers, no erroneous new public project.

## 4. DGS Sheetal Elara Andheri West — comparison only, no data change
- First-party-advertising style domain https://dgslokhandwalavibe.in/ states PM1180002600875, 2/3BHK layout bands and prices quoted **₹2.48Cr++** for 2BHK and **₹4.81Cr+** for 3BHK, with taxes/other charges not on same basis as Way2Paisa's all-inclusive sample quotes.
- Project-specific third-party guide https://housiey.com/projects/dgs-sheetal-elara last updated Oct31 mirrors **₹2.60–6.59 Cr all-inclusive**; no proved direct comparable size-and-total contradiction in this pass. Existing project (dgs-sheetal-elara-andheri-west) and nine indicative unit rows **untouched**. Do not conflate `++` ex-taxes with all-inclusive.
- More verification needed for primary developer corporate official source and flat-specific legal released inventory.

## 5. Final database and production validations
- Project rows **1,908** (prior **1,907**, exactly one new private Evershine project).
- Published projects **683** (unchanged); private **1,225**.
- Published Mumbai/MMR **487**; private Mumbai/MMR **1,141**.
- Active priced inventory for *published* Mumbai/MMR **1,646** (prior **1,656**, nine old Nine Arcs and one inaccurate Kaustubh quote archived).
- Private Mumbai/MMR active stock **0**.
- Published Mumbai/MMR listings with zero active sale inventory **18** (previous 17, Nine Arcs now no live quotes).
- Published Mumbai/MMR projects missing hero **13**.
- Published zero-stock Mumbai/MMR with unsupported remaining structured numerical price, area, or numeric customer area fallback **0**.
- Four source evidence rows; one private project, one private developer added.
- Production sitemap https://www.way2paisa.in/sitemap.xml responded HTTP200 with **683 /projects/** URLs, matches published project count. No leaks from new private candidate.
- No live price changes to retained active inventory; no public project deactivated; no developer emails; no GoDaddy redeploy. Authenticated browser access to paid services not used. The official Nine Arcs C-102 marketing price was **NOT** advertised as a confirmed current price.

## Next opportunities
1. Remaining highest-risk multi-phase/project-portfolio October generic priced stock: Kalpataru Srishti Namaah 11, DGS Sheetal Elara 9, Kaustubh now 10 (only no-price confirmation), Prestige Garden Trails 7 etc; compare exact size/cost basis, not only price headline.
2. Explore newly announced late-Nov/early-Dec Mumbai/MMR launches with first-party project website, available named flat, RERA carpet, developer cost sheet and licensed project media. Publish only on reliable exact stock.
3. Verify Evershine Palazzo joint promoter and mixed use residential vs commercial counts using original MahaRERA detail and official dedicated project release. No speculative insertion of 114 or 156 priced saleable flats.
