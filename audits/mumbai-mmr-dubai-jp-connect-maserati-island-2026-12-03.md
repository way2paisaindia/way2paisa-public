# Mumbai/MMR and Dubai catalogue discovery audit — 3 December 2026

## Summary

Added two new project records to Supabase as **private research entries only**. No published project, live price, inventory allocation, hero image, sitemap entry or production deployment was changed.

- **JP Connect** — Vinay Nagar, Mira Road East, Mumbai/MMR; commercial office and retail.
- **Maserati Island** — Spain Island, The World Islands, Dubai; residential launch.

Database snapshot after the additions:
- Projects: **1,934**
- Published: **683**
- Private: **1,251**
- Published MMR: **487**
- Private MMR: **1,153**
- Published Dubai: **196**
- Private Dubai: **87**
- Active published MMR inventory rows: **1,630**

## 1. JP Connect — added privately

- Project UUID: `fd9dee35-81b1-4d09-b127-a011d5c2e33c`
- Slug: `jp-connect-mira-road`
- Market/category: Mumbai / `commercial_office`
- Location: Mira Road (Vinay Nagar, Mira Road East)
- MahaRERA registration: `PC1330002502082`
- Registered promoter identified in MahaRERA filing extracts: **JP Infra Realty Private Limited** (linked to the existing developer record).
- The first-party project microsite identifies offices of 295 sq.ft. carpet and retail space of 436 sq.ft. carpet, on a stated 1.03-acre site. It shows price as **on request**.
- The microsite still markets possession as December 2032. Two independent filing-derived sources report the revised completion as **30 April 2033**, following an automatic four-month extension. The entry retains this discrepancy in its notes and is not verified for publication.
- Price fields: null. No dated unit cost sheet or currently available numbered commercial unit has been confirmed.
- Inventory rows: 0. Hero image: null. Active/published: false. Verified: false.
- Current public route check: HTTP 404.

Sources:
- First-party project microsite: https://jpconect.com/
- MahaRERA filing extract (ReraGenie): https://reragenie.com/p/jp-connect-miraroad-vinay-nagar-use8twhe/
- Independent filing cross-check (AskRERA): https://askrera.com/projects/jp-connect-miraroad-pc1330002502082/

## 2. Maserati Island — added privately

- Project UUID: `1fdc2f4f-17fb-48ae-a399-b663af2a5ab8`
- Slug: `maserati-island-the-world-islands-dubai`
- Market/category: Dubai / apartment
- Location record created: **The World Islands**, UUID `6e63290f-208b-4f1c-993a-e195b2465527`; project address is Spain Island, The World Islands.
- Developer linked to existing **SAMANA Developers** master record; the launch is marketed by SAMANA Collecta.
- SAMANA Collecta's first-party project page describes six low-rise buildings (G+4+roof), suites and 1–4 bedroom residences, water villas, four beaches and 80+ amenities.
- Maserati's official 9 November 2026 announcement describes a wider masterplan of 840 branded residences, seven water villas and two tree villas, with an initial release of 232 residences.
- Two secondary DLD-derived aggregators report 232 units and DLD project number **4397**. However, their registered legal-entity names conflict (Samana Collecta Real Estate Developments L.L.C. versus Samana Lux Real Estate Developments L.L.C.). The Dubai Land Department's public Project Status page points users to the Dubai REST application for the Mashrooi lookup; a direct DLD record was not retrievable in this pass. Therefore `rera_number` remains null and the 4397 reference is retained only in source notes.
- The developer page advertises starting prices and size ranges, but no price is stored: no dated unit-level cost sheet or currently allocated residence was verified. Size ranges were not inserted as carpet areas because the developer page does not label them as carpet.
- Possession date: not normalized. Maserati's launch announcement says residences are expected ready starting in 2030; secondary registry sources quote 31 December 2030.
- Price fields: null. Carpet fields: null. Inventory rows: 0. Hero image: null. Active/published: false. Verified: false.
- Current public route check: HTTP 404.

Sources:
- First-party project page: https://www.samana-collecta.com/residences/maserati-island
- Official Maserati launch announcement (9 November 2026): https://www.maserati.com/global/en/brand/stories-of-audacity/maserati-island-dubai-branded-residences-unveil
- Secondary DLD-derived record: https://datadubai.ae/projects/maserati-island-by-samana/
- Conflicting legal-entity extract: https://datadxb.com/data/project/maserati-island-by-samana
- Dubai Land Department Project Status Enquiry: https://dubailand.gov.ae/en/eservices/real-estate-project-status-landing/real-estate-project-status

## 3. Existing records and candidates reviewed

- **Avhad Homestead, Mahim West** already exists as a private record with MahaRERA `PR1170002601379`; no duplicate was created. The first-party page continues to identify 1 BHK 455 sq.ft. and 2 BHK 721/724 sq.ft. layouts and December 2029 marketing possession. No fresh verified sale allocation, cost sheet or media reuse permission was found.
- **Oberoi Oceanic** already exists as a private record with RERA `PR1180002600318`; no duplicate was created.
- Existing Avhad records for Bayline Residences, Avhad Millate and Hrub Avhad Beachfront Residences were not duplicated.
- Meriva Shores A/B and St. Regis Dubai Islands were seen in secondary discovery results but were not ingested because first-party project identity/registration was not sufficiently corroborated in this pass.

## 4. Publication and production checks

- JP Connect and Maserati Island: `active=false`, `verified=false`.
- Both projects have blank price fields, no inventory rows and no hero image.
- The new project slugs do not appear in the production sitemap.
- Fresh full XML check: HTTP 200; 693 total `<loc>` entries; 683 `/projects/` URLs. The exact 683 active database slugs matched the sitemap with zero missing or extra project slugs.
- One separate live-interaction fetch transiently reported 682 project URLs; the subsequent full XML retrieval and set comparison returned 683 and matched the database exactly.
- Both new public project routes returned HTTP 404.
- No published records were deactivated or edited. No prices were overwritten. No developer emails or enquiries were sent. No images were copied. No hosting changes or GoDaddy redeployment were performed.

## 5. Outstanding publication gates

JP Connect needs a current dated cost sheet, named available office/retail units, confirmation of the final RERA possession date, and licensed project media.

Maserati Island needs direct DLD/Mashrooi confirmation of project number and registered legal entity, dated costed available units, an unambiguous unit-area basis, and licensed project media.

Both remain private pending those checks.
