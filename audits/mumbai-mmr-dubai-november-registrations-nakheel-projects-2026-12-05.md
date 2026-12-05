# Mumbai/MMR and Dubai new-project intake — 5 December 2026

## Summary

Nine distinct project records were added to Supabase as **private research entries only**: five in Mumbai/MMR and four in Dubai. None was published. All nine have no active inventory rows, no price values, and no project hero image. Dubai DLD/Mashrooi project/phase identifiers were not populated in `rera_number` because direct official project-level verification was not completed in this pass.

### Database snapshot after intake

| Measure | Count |
| --- | ---: |
| Total project records | **1,943** |
| Published projects | **683** |
| Private projects | **1,260** |
| Published MMR | 487 |
| Private MMR | 1,158 |
| Published Dubai | 196 |
| Private Dubai | 91 |
| Active published MMR inventory rows | 1,633 |

The 3 additional active MMR inventory rows compared with the previous baseline are the Marina64 2 BHK / 3 BHK L / 3 BHK R configuration rows added in the separate 4 Dec 2026 correction. This intake did not change any active/published project or inventory.

## Mumbai/MMR additions

### 1. 53 Palatial Tower — Byculla East

- UUID: `0e62470a-2148-4e4b-abd6-e314e8824e86`
- Slug: `53-palatial-tower-by-romell-byculla-east`
- Promoter/developer master: Romell Group (legal promoter on secondary registry index: Romell Real Estate Private Limited)
- MahaRERA: `PR1170002602661`
- Project page: https://www.romellgroup.com/53-palatial-tower/
- Official page confirms G+21, Byculla East address, 2 BHK RERA carpet plans of 742 and 758 sq.ft., 3 BHK RERA carpet 1,113 sq.ft., and price on request.
- A secondary MahaRERA-derived project directory reports a 31 Dec 2030 declared completion and 20 total homes. These values remain secondary until the certificate annexure and current extension history are reviewed.
- No named current available flat, phase/unit allocation, dated cost sheet or authorized Way2Paisa photo-reuse permission verified.
- Price and active inventory rows: **0**. Hero image: null. Active/published: false.

### 2. Aventus Avyukta — Matunga West / Mahim

- UUID: `569a9354-680b-437f-9e6e-24cce924dafc`
- Slug: `aventus-avyukta-matunga-west`
- Legal promoter: Aventus Ace Developers LLP
- MahaRERA: `PR1170002602660`
- Channel-partner statutory disclosure: https://aventusavyukta.com/disclaimer.html
- Project information page: https://aventusavyukta.com/aventus-avyukta-project.html
- The website expressly says it is an ANAROCK-operated channel-partner/information portal, not the developer's own website. It identifies Aventus Ace Developers LLP as promoter and gives the MahaRERA number.
- The channel-partner page markets a G+27 tower, 98 residences, five podium parking levels and 30+ amenities. Those details are retained as partner-marketing claims pending certificate annexure confirmation; no apartment configurations/areas were promoted into inventory.
- A MahaRERA-derived register reports registration 6 Nov 2026 and declared completion 31 Dec 2032. Its village classification is Mahim, while the channel-partner address calls the location Matunga West. The DB record uses the exact site address and Matunga West locality, and the discrepancy is flagged for statutory boundary verification.
- No current free-sale unit allocation, carpet schedule, dated promoter price sheet or Way2Paisa media-reuse permission verified.
- Price and active inventory rows: **0**. Hero image: null. Active/published: false.

### 3. One Marine Drive — Mumbai City

- UUID: `018a394f-fc98-4610-ac65-24d569ed35de`
- Slug: `one-marine-drive-mumbai-city`
- Promoter: HOABL Impactum Land Private Limited (existing developer master record)
- MahaRERA: `PR1170002602745`
- MahaRERA public project page linked from registry extract: https://maharerait.maharashtra.gov.in/public/project/view/67668
- Registry-derived research page: https://deedo.in/mumbai-city/mumbai-city-mumbai-city/one-marine-drive/
- The registry-derived summary reports registration 12 Nov 2026, declared completion 31 Dec 2032, one main building of 20 floors and 21 total units. It reports no matched registered deeds; that absence is not proof of unsold stock.
- The official MahaRERA project page/annexure could not be retrieved and read in this pass. Therefore the exact street address, unit mix, carpet area, current free-sale allocation, price and detailed construction/approval status remain unknown. The record is a limited statutory-intake placeholder, not a customer listing.
- Price and active inventory rows: **0**. Hero image: null. Active/published: false.

## Dubai additions

### 4. Palm Central Private Residences — Palm Jebel Ali

- UUID: `05274228-d044-4849-af8a-64adb69259d5`
- Slug: `palm-central-private-residences-palm-jebel-ali`
- Developer: Nakheel (new developer master record; official website https://www.nakheel.com/)
- Official project page: https://www.nakheel.com/en/new-launches/palm-central-private-residences
- Official Nakheel announcement, 24 Nov 2026: https://www.nakheel.com/en/media-centre/press-releases/news-detail/2026/11/24/nakheel-adds-216-waterfront-apartments-to-palm-central-on-palm-jebel-ali
- The 24 Nov announcement states 216 new homes across three stepped buildings overlooking the Cove waterway between Fronds C and D. Nakheel's official project name is Palm Central Private Residences; Frond D is not used as a formal project/phase name. It identifies the phase mix as 1–5BR apartments, 4BR duplex townhouses and 5BR penthouses. It notes 212 homes announced in Oct 2025 and 222 in Jun 2026, bringing the total announced to 650.
- No project-specific DLD/Mashrooi number was directly verified; no secondary number is stored as a RERA value. Exact release-specific unit availability, unit areas, price list and completion date were not found in the official material reviewed.
- Price and active inventory rows: **0**. Hero image: null. Active/published: false.

### 5. Bay Estate — Dubai Islands

- UUID: `4b954647-dbe1-45d1-9ab6-72b52648d898`
- Slug: `bay-estate-nakheel-dubai-islands`
- Developer: Nakheel
- Official project page: https://www.nakheel.com/en/new-launches/bay-estate
- Official Nakheel announcement, 5 Oct 2026: https://www.nakheel.com/en/media-centre/press-releases/news-detail/2026/10/05/nakheel-unveils-bay-estate-a-new-gated-waterfront-community-at-dubai-islands
- The developer states the launch comprises approximately 360 three- and four-bedroom homes plus beachfront and waterfront plots. The residential collection includes garden villas, attached villas and townhouses across three named collections: Cala, Verda and Agora. The wider masterplan is stated as 653,709 sq.m., with about 2.4 km of beachfront and 6.5 km of waterfront.
- No direct DLD/Mashrooi project identifier, release-specific home/plot allocation, dated price list, area schedule or completion date was confirmed. RERA field remains null.
- Price and active inventory rows: **0**. Hero image: null. Active/published: false.

### 6. Palm Springs by Nakheel — Dubai South

- UUID: `d7d31c82-7024-4822-92d6-71eea826e481`
- Slug: `palm-springs-by-nakheel-dubai-south`
- Developer: Nakheel
- Official project page: https://www.nakheel.com/en/new-launches/palm-springs
- First villas/townhouses announcement, 18 Nov 2026: https://www.nakheel.com/en/media-centre/press-releases/news-detail/2026/11/18/nakheel-unveils-first-villas-and-townhouses-at-palm-springs
- Dubai Holding announcement, 22 Nov 2026: https://www.dubaiholding.com/en/media-hub/press-releases/palm-springs-launch-records-aed-5-5-billion-in-sales-amid-strong-demand-for-family-homes
- Official developer and parent-group sources describe 3–4BR townhouses and 4–5BR villas. Dubai Holding reports all **977 homes in the initial release sold**, with AED5.5bn sales value. It states that further phases are planned and booking for the next release is expected soon, but does not specify the date or unit allocation.
- This is retained solely as a private future-release pipeline entry. It is **not** presented as currently available stock and is distinct from Shapoorji Pallonji Joyville Palm Springs in Virar.
- Price and active inventory rows: **0**. Hero image: null. Active/published: false.

### 7. Mayfair Aarambh — Dadar West / Mahim

- UUID: `c0da99b9-e411-4ef9-bca4-98132d42b9a6`
- Slug: `mayfair-aarambh-dadar-west`
- Promoter named in the registry-derived record: Mayfair Housing
- MahaRERA: `PR1170002602154`
- Registry-derived page: https://deedo.in/mumbai-city/mahim/mayfair-aarambh/
- Official MahaRERA page linked from the registry record: https://maharerait.maharashtra.gov.in/public/project/view/67399
- Registry-derived record reports registration 5 Oct 2026, declared completion 31 Dec 2032, one main building, 11 floors and 52 total registered units; no extension on record as of 5 Dec 2026.
- A separate project marketing microsite, https://mayfairaarambhdadarwest.com/, advertises 1/2/3 BHK, 15 floors, areas and prices, but the domain is not Mayfair Housing's corporate domain and an operator/authorized partner disclosure was not established. Its advertised pricing and configurations were **not** copied into the record. Its locality label Dadar West differs from the registry route's Mahim classification; certificate/address reconciliation remains pending.
- Mayfair Housing's official corporate site, https://www.mayfairhousing.com/, was checked; its visible ongoing-project list did not include Aarambh during this pass. This is a source-quality caveat, not a conclusion that the RERA record is invalid.
- Price, carpet area, configurations and active inventory rows: **0**. Hero image: null. Active/published: false.

### 8. Casadel — Worli

- UUID: `7c0c0948-34d9-4b3a-83b7-4421b53898e1`
- Slug: `casadel-adishakti-associates-worli`
- Promoter: Adishakti Associates (new developer master record)
- MahaRERA: `PR1170002602564`
- Registry-derived page: https://deedo.in/mumbai-city/worli/casadel/
- Official MahaRERA page linked by registry extract: https://maharerait.maharashtra.gov.in/public/project/view/64948
- Registry-derived record reports registration 29 Oct 2026, declared completion 31 Dec 2029, village Worli and CTS 207/208 (part). One secondary directory reports 10 units across two buildings, while other property portals describe differing building/unit configurations; the full statutory annexure has not been read.
- A promoter-owned project website was not found in this pass. Third-party listings mentioning 3 BHK or 2,829 sq.ft. were not treated as verified inventory.
- Price, configuration, carpet area and active inventory rows: **0**. Hero image: null. Active/published: false.

## Further Dubai addition

### 9. Nad Al Sheba Gardens Phase 7 — Dubai

- UUID: `9823eb1a-c7c4-4a20-bb67-43a71403988c`
- Slug: `nad-al-sheba-gardens-phase-7`
- Developer: Meraas (existing developer master)
- Official Meraas announcement, 24 Sep 2026: https://meraas.com/en/latest-post/news/meraas-awards-aed-1-billion-contract-phase-7-nad-al-sheba-gardens
- Official master-development page: https://meraas.com/en/master-development/nad-al-sheba-gardens
- Meraas announced a nearly AED 1 billion construction contract for 272 homes: 130 villas (4–7 bedrooms) and 142 three-bedroom townhouses. The release said construction had commenced onsite and anticipated completion in Q2 2028. This is an overall construction programme, not an individual-unit handover guarantee or DLD-verified completion date.
- No project/phase DLD/Mashrooi ID, current released units, dated prices, unit areas or image-reuse permission were confirmed. No RERA/DLD number or inventory was stored.
- Price and active inventory rows: **0**. Hero image: null. Active/published: false.

## Existing project enrichment / no-duplicate findings

- **Solaya** is already represented by a canonical private umbrella record (`meraas-solaya`) and a duplicate placeholder already quarantined. Meraas/BGRE's 16 Nov 2026 official release (https://meraas.com/en/latest-post/news/meraas-and-bgre-launch-new-phase-solaya-beachfront-residences-jumeirah-1) announces another collection in the 234-home, nine-building, 40-acre community: 2–5BR Classic residences, 4BR Signature duplexes with private gardens/pools and a penthouse. The release does not state the new phase's exact unit count or DLD phase ID. Source provenance was added to the canonical record; no duplicate was created and the umbrella remains private pending phase split.
- **Avasa — Stable Evershine / ESTO**, Kandivali East, MahaRERA `PR1180002601627`, already exists as a private record. Its official/marketing project site https://www.avasaveda.co.in/avasa was found; no duplicate was created.
- The newly discovered MMR records **Amrut Greens**, **Gami Telon**, **The Lakefront Residences**, **Evershine Palazzo** and several late-2026 launch/phase names were already present as private records. They were not duplicated.
- Emaar's 2026 AED 200bn Dubai masterplan announcement still does not state a formal masterplan/project name in the official public summary; no speculative placeholder was created.
- Other Dubai launch references reviewed were either already represented (for example, Solaya, The Arts District by Binghatti, Lilac at DAMAC Hills) or lacked a distinct project/phase identifier.

## Existing record reconciliation

- Suraj Nova already existed as a private Mumbai record under RERA `PR1170002602806`; no duplicate was created. Its developer-controlled page now shows current 1/2 BHK plans and G+21 details, but the footer repeats legacy Suraj Vitalis wording and a different MahaRERA number `P51900031447`. The existing record retains `PR1170002602806`, supported by the 21 Nov 2026 issuer launch disclosure. The stale footer mismatch was added to internal source notes and data-quality flags.
- Existing late-2026 private MMR candidates such as 32 Vakratunda Vedanta, 36th Avenue, Mayfair Hari Om, Veena Sky Park and Supreme Boulevard Wing C were not duplicated.
- Existing Shapoorji Joyville Palm Springs in Virar is separate from Palm Springs by Nakheel in Dubai.

## Publication and production checks

- All nine new project records: `active=false`, `verified=false`.
- All nine: no current active inventory rows.
- All nine: price fields null and hero image null.
- No images copied or reused.
- All nine new customer project routes return **HTTP 404**.
- Fresh full production sitemap XML returned HTTP 200 with 693 total `<loc>` entries and **683 project URLs**.
- Exact set comparison: **683 active project slugs matched 683 project URLs**, with zero missing or extra slugs. None of the nine new slugs appears in the sitemap.
- No existing project or price was overwritten; no developer emails or enquiries were sent; no GoDaddy/hosting changes or production deployment were performed.

## Outstanding gates before any future publication

- **53 Palatial Tower:** confirm current named sale units, exact flat/phase/floor and signed price sheet; verify latest RERA completion and image reuse rights.
- **Aventus Avyukta:** reconcile Mahim vs Matunga West classification from certificate/plot, obtain full sanctioned unit/carpet schedule, developer-side current stock/price and authorized media.
- **One Marine Drive:** retrieve and review the official MahaRERA certificate/project page and annexures; confirm exact address, residential unit type, areas, free-sale allocations, dated pricing and project material.
- **Palm Central:** validate DLD/Mashrooi registered project/phase reference, current allocated units, dated cost sheet, unit areas and authorized media.
- **Bay Estate:** verify DLD/Mashrooi project reference, phase inventory and costs, plot/home sizes and official completion details.
- **Palm Springs by Nakheel:** await the next official release, its unit allocation, price list, size schedule and DLD phase record. The initial 977-home tranche remains sold out.



## Second autonomous intake — 5 December 2026

A further **nine distinct project records** were added to Supabase as private research entries: **seven Mumbai projects and two Dubai projects**. This is a separate intake from the nine records listed above.

### Second intake — Mumbai

| Project | Location | Registration / identity | Private review note |
| --- | --- | --- | --- |
| Om Ashirwad CHSL Redeveloped (Ivara) | Eksar / Borivali West | MahaRERA PR1180002602748 | Filing summary reports 27 units including 20 rehab units; any free-sale allocation is unconfirmed. A source filing-update date predates the stated registration date, so progress/sales metrics are not relied upon. |
| Meridian by Laxmi Leela | Goregaon West / Pahadi Goregaon | MahaRERA PR1180002602711 | Filing summaries report 79 units and SRA context; wing/building descriptions conflict. No configuration or saleable schedule copied. |
| Sadhana Divine | Malad South / Malad West | MahaRERA PM1180002602693 | Mixed-use registration; summaries report 51 total units and 26 rehab units. A deviation in the allotment-letter format is reported; free-sale split remains unverified. |
| Jade Courtyard | Sion West | MahaRERA PR1170002602276 | Filing summaries report 103 units and 56 rehab units; sources differ on building/wing count. |
| Vishnu Meridian | Matunga East / Ward F-North | MahaRERA PR1170002602382 | Filing summaries report 22 units, including 9 rehab and 1 reserved; the remaining units are not assumed to be open-market stock. |
| Privia Navkar | Namdev Kholi Marg, PIN 400022 | MahaRERA PR1170002602100 | One building appears in the certificate index; no unit schedule was confirmed. Source locality descriptions conflict between Sion East and Vidhyavihar West. |
| The New Pragati CHS Ltd | Dadar West | MahaRERA PR1170002602489 | Filing summaries report one 12-floor building and 24 homes. No external-sale allocation was verified for this CHS redevelopment. |

### Second intake — Dubai

| Project | Location | Identity / source | Private review note |
| --- | --- | --- | --- |
| Maravea Residences | Dubai Islands | Enzo Developers official project page; secondary DLD index reports Project 4189 | Official developer pages identify 63 residences, eight residential floors and Q4 2028 as a target handover. EOIs are stated to be open. DLD Project 4189 is retained as a secondary-index reference pending direct DLD confirmation; no unit prices, unit areas or current allocated inventory entered. |
| Nad Al Sheba Gardens Phase 12 | Nad Al Sheba Gardens | Meraas official Phase 12 page and brochure | Meraas identifies Phase 12 as the final phase of the master development. No phase-level DLD reference, current villa allocation, price list, plot/built-up schedule or handover date was verified. This is a distinct phase from Phase 7 already staged above. |

### Database controls and current snapshot after the second intake

All nine records were checked after insertion. Each has `active=false`, `verified=false`, `launch_stage=private_research_hold`, blank price fields, blank carpet-area fields, no hero image and zero inventory rows. Every entry has at least two project-source records; Maravea has three. No existing published project or inventory row was changed, no external party was contacted and no site deployment was performed.

| Measure | Current count |
| --- | ---: |
| Total project records | **1,952** |
| Published / active projects | **683** |
| Private projects | **1,269** |
| Mumbai market — active | 368 |
| Mumbai market — private | 803 |
| MMR market — active | 119 |
| MMR market — private | 362 |
| Mumbai + MMR combined — active | **487** |
| Mumbai + MMR combined — private | **1,165** |
| Dubai market — active | 196 |
| Dubai market — private | 93 |

The database uses both `Mumbai` and `MMR` as market labels. The combined Mumbai+MMR figures above sum those two labels; they should not be mistaken for the `market='MMR'` subset alone.

### Candidates deliberately not added in this intake

- Truearth ICON and Prime Icon: the reviewed registration summaries identify mixed-use / zero-residential-unit or no unit-schedule conditions; no residential unit listing was created.
- Supreme Boulevard Chembur Wing C: already exists as a private, separate RERA phase record; no duplicate was created.
- Element by Iman: launch and sold-out reports conflict; no current availability or exact regulatory identity was verified.
- ELEV14: the developer page's MahaRERA number field was blank in the reviewed material; no statutory registration was confirmed.
- The Grounds by Aldar and Chavelle by Imtiaz: official coming-soon / teaser material was found, but exact project registration, phase-level sales details and sufficiently clear public location/stock were not established.

### Source register for this second intake

**Dubai**
- Maravea official developer page: https://maravea.enzodevelopers.com/
- Enzo official projects catalogue: https://enzodevelopers.com/projects/
- DLD-index cross-check (secondary only): https://dubairealestateiq.com/project/maravea-residences
- Meraas Phase 12 official page: https://nasg.meraas.com/
- Meraas Phase 12 brochure: https://meraas.com/sites/default/files/2026-11/Nad%20Al%20Sheba%20Gardens%20Phase12%20Brochure.pdf

**Mumbai**
- Om Ashirwad (Ivara): https://reragenie.com/p/om-ashirwad-chsl-redeveloped-ivara-indian-cdoqm56x/ and https://nestasure.in/preview/PR1180002602748
- Meridian by Laxmi Leela: https://askrera.com/projects/meridian-by-laxmi-leela-pr1180002602711/ and https://www.rerainspector.com/projects/68087/PR1180002602711
- Sadhana Divine: https://reragenie.com/p/sadhana-divine-malad-azlgswpk/ and https://askrera.com/projects/sadhana-divine-pm1180002602693/
- Jade Courtyard: https://askrera.com/projects/jade-courtyard-pr1170002602276/ and https://deedo.in/mumbai-city/sion/jade-courtyard/
- Vishnu Meridian: https://askrera.com/projects/vishnu-meridian-pr1170002602382/ and https://deedo.in/mumbai-city/ward-fnorth/vishnu-meridian/
- Privia Navkar: https://deedo.in/mumbai-city/sion-east/privia-navkar/ and https://gharkundli.com/projects/168874
- The New Pragati CHS Ltd: https://deedo.in/mumbai-city/ward-gnorth/the-new-pragati-chs-ltd/ and https://gharkundli.com/projects/242502

The 683 active-project count did not change with this intake. The public Mumbai+MMR property-results page continues to report 487 projects; these nine private records were not promoted into the published catalogue.


## Live production QA — 5 December 2026

A fresh browser-rendered check was made against the public production site after the second intake. No deployment or site content change was made.

- Sitemap title reports **693 total URLs** (10 static/guide routes plus **683 project routes**).
- The exact live sitemap text contains **683 `/projects/` URLs**.
- All **18 newly staged project slugs** from the two 5 December intakes are absent from the live sitemap.
- Live `/properties?market=Mumbai` renders **487 projects found** and displays the public catalogue.
- Live `/properties?market=Dubai` renders **196 projects found** and displays the public Dubai catalogue.
- The Akala Hotels and Residences project detail route returned a fully rendered project page with the published Dubai project facts, inventory snapshot and page metadata.

This confirms the earlier search-index snapshot showing zero Dubai results was stale: the live browser-rendered page currently returns 196. Public project exposure remains exactly 683 URLs; the 18 staged entries stay private by their database flags and are not included in sitemap output.


## Third autonomous intake — 5 December 2026

A third discovery pass added **four additional private records**: three MahaRERA commercial projects in Mumbai and one identity-only Aldar watchlist entry in Dubai. This is a separate intake from the prior two batches.

### Mumbai additions

| Project | Locality | MahaRERA | Registry-derived facts and restrictions |
| --- | --- | --- | --- |
| Amelia | Khar / Bandra | PC1180002602238 | Registered 9 Oct 2026; legal promoter Pittie Antariksh GRL Private Limited; MahaRERA identifies Commercial project type, signed certificate, one named wing and 7 untyped units. Registry-derived summary shows 10 floors, while marketing pages claim 17. No current office/retail allocation, unit-area schedule or price verified. |
| Vraj Premiere | Andheri West / Ambivali | PC1180002602219 | Registered 9 Oct 2026; promoter Vraj BVG Infrasheltors LLP; Commercial project type; 21 registered units, CTS 844/15/A, 2,226 sq.m. land and 173 parking spaces in filing summaries. MahaRERA-derived material shows 7 floors/one wing; some indexes say two buildings and marketing claims 17 floors. No allocation or current saleable quote confirmed. The project microsite expressly states it is managed by a marketing partner and is not the official website. |
| Kush Icon | Malad West | PC1180002602227 | Registered 9 Oct 2026; promoter Kush Realcon LLP; Commercial project type; 29 registered units, CTS 600 and 600/1–24, 852 sq.m. land, 1,035 sq.m. sanctioned built-up area and 26 parking spaces. Registry-derived summaries differ on building/floor presentation: four sanctioned floors in the annexure, with some pages referring to 23 proposed floors. No current saleable unit allocation or pricing confirmed. Some broker-facing descriptions call it residential; the statutory classification is retained as Commercial. |

**Classification control:** The number of units filed in a commercial MahaRERA project does not establish current free-sale units, and it does not establish an office/shop mix. No inventory rows have been created for any of these three projects.

### Dubai watchlist addition

| Project | Developer | Official evidence | Private status |
| --- | --- | --- | --- |
| The Grounds by Aldar | Aldar Properties PJSC | Dedicated Aldar project page: https://www.aldar.com/properties/en/thegrounds | Aldar's page displayed only “Page Coming Soon”. Exact district, asset type, phase/DLD registration, unit mix, sales status, prices and handover are not stated on the page reviewed. This is an identity-only watchlist record, not a bookable listing. |

### Additional candidates reviewed but not added

- **Element by IMAN, Dubai Science Park:** IMAN Developers' official 28 Nov 2026 announcement states that all 158 residences sold within one hour of opening sales. It is not staged as a current residential sale opportunity; retail-unit availability was not confirmed. Official source: https://www.imandevelopers.com/media-centers/element-by-iman-in-dubai-science-park-sells-out-in-one-hour
- **Tilal Binghatti:** already exists in the catalogue under DLD Project 4471; another duplicate was not created.
- **Lodha Elise, Namo Whispering Bliss, Oberoi Oceanic and Emaar's Albero, Baystar by Vida, Altan and other current launches** were already represented by existing records.
- **DGS Sheetal Kamdhenu:** not added as a distinct project because the cited registration number maps to existing DGS Sheetal Sky (Gurudarshan), not to a new separate registration for Kamdhenu.
- **The Grounds:** not populated with villa, townhouse, unit, location or price information from broker/social posts; only the official Aldar placeholder was used.

### Database snapshot after the third intake

All four new project records have `active=false` and `verified=false`; no price, carpet-area or hero-image fields were populated. All four have **zero inventory rows**. Source rows: Amelia 5, Vraj Premiere 5, Kush Icon 4, The Grounds 1.

| Measure | Current count |
| --- | ---: |
| Total project records | **1,956** |
| Published / active projects | **683** |
| Private projects | **1,273** |
| Mumbai market — active | 368 |
| Mumbai market — private | 806 |
| MMR market — active | 119 |
| MMR market — private | 362 |
| Mumbai + MMR combined — active | **487** |
| Mumbai + MMR combined — private | **1,168** |
| Dubai market — active | 196 |
| Dubai market — private | 94 |

The combined Mumbai+MMR totals include two distinct database market labels; they should not be confused with the `market='MMR'` subset alone.

### Source register for the third intake

**Amelia**
- MahaRERA public record: https://maharerait.maharashtra.gov.in/public/project/view/66227
- Deedo MahaRERA-derived register: https://deedo.in/mumbai-suburban/bandra/amelia/
- Pittie Group corporate site: https://pittiegroup.com/
- Independent commercial project profile: https://www.mumbaipropertyexchange.com/project/amelia-khar-west/34015
- Additional project profile and recorded height discrepancy: https://www.realestatemumbai.com/amelia-khar-west-project-34015

**Vraj Premiere**
- Deedo MahaRERA-derived register: https://deedo.in/mumbai-suburban/ambivali/vraj-premiere/
- AskRERA public filing summary: https://askrera.com/projects/vraj-premiere-pc1180002602219/
- Horizon registry mirror: https://gethorizon.in/projects/vraj-premiere-ambivali-andheri-q26sbpdc
- Vraj Premiere marketing microsite, disclosing that it is not the official website: https://vrajpremiere.com/
- Additional project listing: https://www.nobrokerage.com/project/details/vraj-premiere-andheriwest-7545

**Kush Icon**
- Deedo MahaRERA-derived register: https://deedo.in/mumbai-suburban/malad/kush-icon/
- AskRERA public filing summary: https://askrera.com/projects/kush-icon-pc1180002602227/
- Horizon registry mirror: https://gethorizon.in/projects/kush-icon-malad-borivali-1f0s9wd7
- CityAir public MahaRERA extract: https://cityair.in/kush-icon-malad-mumbai-suburban-rera-project.html
- Independent registration page: https://www.mumbaipropertyexchange.com/maharera-project/kush-icon/PC1180002602227

**The Grounds**
- Aldar official placeholder page: https://www.aldar.com/properties/en/thegrounds

### Live production QA — after the third intake

A fresh live browser check was performed after staging these records. No deployment or production content change was made.

- Sitemap title reports **693 total URLs**, including **683 project URLs**.
- All four new slugs are absent from the live sitemap.
- The four new project detail routes return HTTP 404, as expected for inactive/private records.
- Live `/properties?market=Mumbai` reports **487 projects found**.
- Live `/properties?market=Dubai` reports **196 projects found**.

The public catalogue remains at 683 project routes. None of the four new entries was exposed or published, and no existing published project or inventory row was changed.


## Fourth autonomous intake — 5 December 2026

A fourth discovery pass added **11 distinct project records** as private research entries: **three Mumbai**, **four MMR**, and **four Dubai**. A total of **31 source rows** were attached. No new records were published.

### Mumbai additions

| Project | MahaRERA | Registry-derived identity | Private review note |
| --- | --- | --- | --- |
| Adityaraj Celeste — Mulund | PM1180002602662 | Promoter Adityaraj Mayur LLP; residential/redevelopment | Filing summaries differ: AskRERA reports 215 units (including 56 rehab and 108 reserved), while GharKundli reports 202 homes. The discrepancy is flagged. No current promoter sale allocation or dated price sheet verified. |
| Padmara 102 — Oshiwara / Andheri West | PM1180002602594 | Promoter Parshwa Padmavati Projects Private Limited; mixed-use redevelopment | Filing summary reports 288 units across two wings, 84 rehabilitation and 14 reserved. The November filing snapshot shows no bookings, but this is not proof of today's available stock. No unit allocation or price list verified. |
| Hariko Complex — Kanheri / Borivali | PM1180002602593 | Promoter Hariko Properties LLP; mixed-use / SRA redevelopment | Filing-derived summaries report 373 units across four wings and 68 rehabilitation units; another filing analysis identifies 44 landowner-share units outside promoter sale. Inventory totals differ between sources and remain flagged. No present sale allocation verified. |

### MMR additions

| Project | MahaRERA | Location | Private review note |
| --- | --- | --- | --- |
| Admire Nirvana | PR1270002602703 | Plot 231, Sector 10, Kharghar | Filing summary reports 56 residential units in one building, including 23 landowner-share units. No current promoter allocation or price list verified. |
| Bhagwati Avenoir | PR1270002602687 | Plot 2, Sector 19A, Kharghar | Filing summaries report 166 residential units in one building. A November 2026 no-booking snapshot is not treated as current available inventory. |
| Haware Rise | PC1330002602700 | Plot D-205, Turbhe MIDC | Commercial project. Filing summaries report 245 units in one wing and a 32-floor structure within a 34-floor proposal. No current office-size schedule, sale allocation or price list verified. |
| Vertis Skye | PM1270002602722 | Plot 135, Sector 26, Ulwe Pushpak Node | Mixed-use project. AskRERA reports 92 units while GharKundli reports 80 homes; the discrepancy and the saleable residential/commercial mix remain unresolved. |

### Dubai additions

| Project | Identity | First-party / registry notes | Private review note |
| --- | --- | --- | --- |
| Lyra at Ghaf Woods | Majid Al Futtaim launch; DLD Project No. 4520 reported by a DLD-derived index | Developer's 12 Nov 2026 release describes 348 one- and two-bedroom apartments. The DLD-derived index reports Project 4520 and 348 units, while another index says it could not find the project in the DLD register as at 3 Dec 2026. | DLD identity conflict must be reconciled. No current unit allocation, price, area schedule or licensed imagery verified. |
| East Residence 2 at Serenia District | Palma Development tower, Jumeirah Islands | Official Palma page and masterplan identify East Residence 2 as a distinct tower; developer floor-plan booklet exists. | No independently confirmed DLD project ID, current release, price, bookable allocation or handover date. Kept as an identity-only private watchlist entry. |
| East Residence 3 at Serenia District | Palma Development tower, Jumeirah Islands | Official Palma masterplan and factsheet identify East Residence 3 as a separate tower from East Residence 2. | No independently confirmed DLD project ID, current release, price, bookable allocation or handover date. Kept as an identity-only private watchlist entry. |
| The St. Regis Residences at Dubai Islands | Avenew Development; DLD Project No. 4570 reported by a DLD-derived registry | Avenew's official project page/factsheet describes 248 residences. A DLD-derived register reports 253 total units (249 residential plus 4 retail), a 19 Oct 2026 completion date and 0% progress at an inspection on 16 Nov 2026. | Unit-count and already-past completion-date anomaly unresolved. Not published; no price, availability, handover claim or licensed media used. The project is by Avenew under a brand licence, not by the hospitality brand owner. |

### Duplicate control and candidates not added

- **DLF The Westpark Phase-1B** was found already staged under MahaRERA PR1181012602591; no duplicate was created. Its current sale allocation, Phase-1B floor plans and licensed Phase-1B images remain outstanding.
- Existing staged entries including 36th Avenue, 32 Vakratunda Vedanta, Mayfair Hari Om, Veena Sky Park, and The Grounds by Aldar were not duplicated.
- Ranade Cottage, Tropical One, H. Rishabraj Evergreen and Nirvaana Greens were reviewed as newly registered names but not added in this pass: current saleable identity/allocations and first-party project details were not sufficiently resolved for this intake.
- New Gokul Co-operative Housing Society, Hira Apartment CHS and several other Vasai/Palghar registrations were not added because the reviewed evidence did not establish distinct open-market sale inventory.
- East Residence 2 and 3 are staged as separate developer-named towers, not as independently RERA-verified sale launches.

### Database snapshot after the fourth intake

All 11 new records were checked after insertion. Each has active=false, verified=false, featured=false, and launch_stage=private_research_hold. All price fields, carpet-area fields and hero image fields are null. Every new record has **zero inventory rows**. Each has two or three source rows. New developer/location master records created for this intake are inactive to avoid exposing unreviewed masters in customer-facing filters.

| Measure | Current count |
| --- | ---: |
| Total project records | **1,967** |
| Published / active projects | **683** |
| Private projects | **1,284** |
| Mumbai market — active | 368 |
| Mumbai market — private | 809 |
| MMR market — active | 119 |
| MMR market — private | 366 |
| Mumbai + MMR combined — active | **487** |
| Mumbai + MMR combined — private | **1,175** |
| Dubai market — active | 196 |
| Dubai market — private | 98 |

The combined Mumbai + MMR figures sum the separate Mumbai and MMR labels in the database. They should not be confused with the MMR-only subset.

### Source register for the fourth intake

**Mumbai**
- Adityaraj Celeste — MahaRERA: https://maharerait.maharashtra.gov.in/public/project/view/67809 ; AskRERA: https://askrera.com/projects/adityaraj-celeste-pm1180002602662/ ; GharKundli cross-check: https://gharkundli.com/projects/241294
- Padmara 102 — MahaRERA: https://maharerait.maharashtra.gov.in/public/project/view/66573 ; AskRERA: https://askrera.com/projects/padmara-102-pm1180002602594/ ; independent project filing cross-check: https://www.mumbaipropertyexchange.com/maharera-project/padmara-102/PM1180002602594
- Hariko Complex — MahaRERA: https://maharerait.maharashtra.gov.in/public/project/view/62261 ; AskRERA: https://askrera.com/projects/hariko-complex-pm1180002602593/ ; ReraGenie filing analysis: https://reragenie.com/p/hariko-complex-borivali-5hcz1j8s/

**MMR**
- Admire Nirvana — MahaRERA: https://maharerait.maharashtra.gov.in/public/project/view/67891 ; AskRERA: https://askrera.com/projects/admire-nirvana-pr1270002602703/
- Bhagwati Avenoir — MahaRERA: https://maharerait.maharashtra.gov.in/public/project/view/66959 ; AskRERA: https://askrera.com/projects/bhagwati-avenoir-pr1270002602687/ ; filing snapshot: https://quietlist.in/mumbai/bhagwati-avenoir
- Haware Rise — MahaRERA: https://maharerait.maharashtra.gov.in/public/project/view/67828 ; AskRERA: https://askrera.com/projects/haware-rise-pc1330002602700/ ; filing snapshot: https://quietlist.in/mumbai/haware-rise
- Vertis Skye — MahaRERA: https://maharerait.maharashtra.gov.in/public/project/view/67387 ; AskRERA: https://askrera.com/projects/vertis-skye-pm1270002602722/ ; independent count cross-check: https://gharkundli.com/projects/247910

**Dubai**
- Lyra at Ghaf Woods — Majid Al Futtaim official announcement: https://www.majidalfuttaim.com/en/media-centre/press-releases/detail/2026/11/majid-alfuttaim-expands-ghaf-woods-residential-offering-with-launch-of-lyra ; DLD-derived record: https://datadxb.com/data/project/lyra
- East Residence 2 — Palma official project page: https://palmaholding.com/east-residence-2-serenia-district/ ; official masterplan: https://palmaholding.com/east-residences-serenia-district/ ; official floor-plan booklet: https://palmaholding.com/wp-content/uploads/2026/01/1.-East-Residence-2-Floorplan-Booklet.pdf
- East Residence 3 — Palma official masterplan: https://palmaholding.com/east-residences-serenia-district/ ; official factsheet: https://palmaholding.com/wp-content/uploads/2026/01/East-Residence-3-Fact-Sheet.pdf
- The St. Regis Residences at Dubai Islands — Avenew official page: https://avenewdevelopment.ae/projects/the-st-regis-residences-at-dubai-islands/ ; official factsheet: https://avenewdevelopment.ae/static/projects/stregis/documents/SRR-Dubai-Islands-Factsheet_v2.pdf ; DLD-derived cross-check: https://datadubai.ae/projects/the-st-regis-residences/

### Live production QA — after the fourth intake

A fresh live browser check was performed after staging these records. No deployment or production content change was made.

- Sitemap title remains **693 total URLs**, including **683 project URLs**.
- All **11 new slugs** are absent from the public sitemap.
- All **11 new project detail routes** return **HTTP 404**, as expected for inactive/private records.
- Live /properties?market=Mumbai returns **487 projects found**; the same combined Mumbai/MMR catalogue is returned on the market=MMR route.
- Live /properties?market=Dubai returns **196 projects found**.
- Published total remains **683**; no existing published project, price or inventory row was changed.
- No image was copied, no developer email/enquiry was sent, and no hosting change or production deployment was performed.

## Outstanding release gates

No record in this intake is cleared for public publication. For each project, obtain a dated promoter-issued and legally attributable sale allocation, exact numbered sale units, carpet/usable area, complete current cost sheet, approved possession/completion basis and proof that project imagery can be used by Way2Paisa. Resolve the unit-count conflicts for Adityaraj Celeste, Vertis Skye and The St. Regis Residences, and the Dubai DLD status/completion discrepancies for Lyra and The St. Regis, before changing any public-facing project claims.


## Publication-first audit — 5 December 2026

Following the instruction to prioritize public listings over adding more private research records, the existing private catalogue was audited for projects that could be promoted without guessing or weakening the publication rules.

### Database release-gate result

A fresh Supabase query returned:

| Measure | Count |
| --- | ---: |
| Published / active projects | **683** |
| Private projects | **1,284** |
| Private projects with any active inventory row | **0** |
| Private projects with approved/licensed active project media | **1** |
| Private projects having both active inventory and approved/licensed media | **0** |

The single private record with approved media is **Prestige Ocean Towers - North** (MahaRERA P51900053993), which is explicitly quarantined as a duplicate tower alias of the canonical Prestige Ocean Towers project. It has zero active inventory rows and must not be published as a separate project. Therefore, no private record currently satisfies even the two core operational gates of a current inventory snapshot and approved media.

This is not a reason to flip an `active` flag. Doing so would create public project pages without confirmed saleable inventory and could expose an alias/duplicate or stale pricing. No private record was activated and no live project, price or inventory was changed.

### Existing private candidates rechecked

- **Godrej Reserve — Wing 2** (MahaRERA P51800079457): Godrej's official landing page confirms 3 and 4 BHK homes and project amenities, but does not publish a dated Wing-2-specific cost sheet or bookable unit allocation. Its marketing page also carries a “Marketed By Digitheist” footer. The broader project's 3/4 BHK marketing claims are not treated as Wing-2 current inventory.
- **Sayba Royal** (MahaRERA P51800078687): Sayba Group's official page confirms Nehru Nagar, Kurla East, 1 and 2 BHK and the RERA number. It also claims OC received, while the project record is marked under construction; that status conflict needs certificate/OC verification. The page does not expose carpet-area schedule, current unit allocation or dated prices.
- **Advent Deepak** (MahaRERA P51800054861): Advent Developers' official page confirms Malad West, G+22 and 1.5/2/3 BHK. It does not expose a current price list or exact saleable-unit allocation. Earlier official-vs-secondary configuration discrepancies remain unresolved.
- **Hiranandani Bluecrest** (MahaRERA PR1180002602042): House of Hiranandani's official Mumbai page confirms 2/3 BHK, Borivali West and under-construction status. Current promoter stock, exact carpet schedule, cost sheet and media reuse permission are not stated on that page.

These checks improve the shortlist but do not clear any of the four for public publication.

### Next publication priority

The next work should be a conversion pass on already-staged Mumbai/MMR projects—not another batch of identity-only entries. The order is:
1. Obtain or locate a dated first-party saleable-unit schedule and full cost sheet for a specific registered phase/tower.
2. Verify carpet area and current availability against the same phase and dated source.
3. Clear project images for Way2Paisa reuse or use assets for which explicit reuse permission is documented.
4. Complete the overview, amenities, developer identity, address/map and source timestamps.
5. Only then set `verified=true` and `active=true`, and verify the live detail page, catalogue count and sitemap.

No developer emails, enquiries, contact forms, deployment or hosting changes were made. The public catalogue remains at **683 project URLs** until a project clears all release gates.


### Publication conversion check — Sunteck Belvedere Park (5 Dec 2026)

This was selected as a high-priority conversion candidate because its private record already contains four inactive research price rows and a first-party launch page. The developer's live page and official brochure were fetched again.

- Sunteck's official project page confirms MahaRERA **PR1331012602464**, 2 and 3 BHK deck residences, two 50-storey towers, a site address near Miragaon Metro Station and the legal promoter Amenity Buildcon Pvt Ltd.
- The official brochure says the project is being developed phase-wise and expressly states that images, plans, amenities, elevations, specifications, footages and dimensions are for representation purposes only. It does **not** provide registered carpet areas, a dated cost sheet, a current saleable-unit list or a possession date.
- The brochure also labels at least one visual “AI generated image used for representation purposes only”; these renders are not treated as genuine project photographs or approved Way2Paisa promotional assets.
- The four price/area pairs previously found in a third-party guide remain inactive research only. They are not promoted to public prices or active inventory because they are not attributable to a specific numbered promoter-sale unit and are not supported by a dated promoter-issued cost sheet.
- Result: **not cleared for publication**. The next missing items are the phase-specific registered carpet schedule, numbered current promoter allocation, signed dated cost sheet, official possession basis, exact map pin and licensed non-AI project media.

This candidate review did not alter the database, any inventory status, published listing, site or deployment.


### Publication conversion check — Haware One & Only Crown, Bandra East (5 Dec 2026)

This existing private Mumbai record was re-opened because December launch coverage says bookings are open. No new project row was created.

- MahaRERA-derived registration certificate record confirms **PR1180002602298**, promoter Haware Housing, registered 14 Oct 2026, registered plot reference CTS 607 (Part), Building 34 (Part), and RERA completion 31 Dec 2031. The record's coordinates are parcel-level, not a verified building entrance. (Deedo registration-certificate index: https://deedo.in/mumbai-suburban/bandra-kurla/one-only-crown-by-haware-properties/)
- December 3 reporting describes bookings open and a 2/3 BHK product, but it carries two materially different pricing presentations: base/starting figures from ₹2.61 Cr (2 BHK) and ₹3.60 Cr (3 BHK), versus an all-inclusive range of ₹3.11–4.50 Cr. A second partner source gives 2 BHK 685–704 sq.ft. and 3 BHK 947–975 sq.ft., while another marketing site for the same RERA number shows different area ranges (714–740 and 947–1,054 sq.ft.). These ranges cannot be treated as a single verified current unit schedule.
- The official Haware domain could not be fetched in this pass. The brochure PDF found on a third-party CDN was not accepted as a first-party source or media licence; its image pages are labelled “Artist's impression”. Third-party pages include contradictory launch claims and one misidentifies the project RERA/promoter.
- Result: **still not publishable**. Required before release: official Haware-issued, dated cost sheet; unit-number-level promoter allocation and current availability; MahaRERA-approved carpet area / sanctioned plans resolving the area discrepancy; exact entrance pin; and explicit rights clearance for non-AI project photography or renders.

No price or carpet values were written to the database, no inventory was activated, no third-party images were copied, and no listing was published. The candidate remains private and unverified.
