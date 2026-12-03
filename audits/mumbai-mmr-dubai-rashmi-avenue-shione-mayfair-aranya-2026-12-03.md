# Mumbai/MMR and Dubai catalogue continuation — 3 December 2026

## Live Supabase snapshot

Before this cycle:
- Total projects: 1,930
- Published: 683
- Private: 1,247
- Published Mumbai/MMR: 487
- Private Mumbai/MMR: 1,151
- Published Dubai: 196
- Private Dubai: 85
- Active published Mumbai/MMR inventory rows: 1,630

After this cycle:
- Total projects: 1,932
- Published: 683
- Private: 1,249
- Published Mumbai/MMR: 487
- Private Mumbai/MMR: 1,152
- Published Dubai: 196
- Private Dubai: 86
- Active published Mumbai/MMR inventory rows: 1,630

Net new catalogue intake: two private projects (one MMR, one Dubai). No public count or public inventory change.

## New Mumbai/MMR private record: Rashmi Avenue — Dahisar West

- UUID: `16ed04e9-9346-4ea1-82d1-e3b23ce01ab1`
- Slug: `rashmi-avenue-dahisar-west`
- MahaRERA: `PM1180002600962`
- Legal promoter relationship: existing developer row “Modi's Navnirman Limited”.
- Location row created: Dahisar West, Western Suburbs.
- First-party official project page: https://modisnavnirman.com/portfolio/rashmi-avenue/
- Corporate site: https://modisnavnirman.com/
- First-party page describes Kandarpada/Dahisar West, residential & commercial use, marketed 1/2/3 BHK, two wings, 18 floors, 226 flats plus 14 shops = 240.
- Secondary registry-derived project listing at https://www.mumbaipropertyexchange.com/project/rashmi-avenue-dahisar-west/33758 identifies PM1180002600962 and Modi's Navnirman Limited, but reports 140 registered homes, Wing A 68 + Wing B 72, up to 22 floors and a MahaRERA proposed Dec 2029 possession date; page says primary inventory is not currently confirmed. Another summary at https://askrera.com/projects/rashmi-avenue-pm1180002600962/ also reports 140 homes.
- This is a material discrepancy: 240 units/18 floors on promoter's current marketing page versus 140 homes/up to 22 floors in registry-derived data. Official project page itself does not provide a current available flat price or live unit list. No possession date normalized because the project filing and secondary revised-date references conflict.
- Stored `category=other` (mixed-use), `active=false`, `verified=false`, RERA number retained, no price/area numeric data, no hero image and no inventory. Three project source rows record the promoter page, registry-derived listing and independent cross-check. Candidate remains private pending the current MahaRERA certificate/approved plans and promoter flat-level release.

## New Dubai private record: SHIONE by BEYOND — Dubai Islands

- UUID: `804127c1-32fa-48b5-a96a-7681117e6ea6`
- Slug: `shione-by-beyond-dubai-islands`
- Developer: existing BEYOND Developments record.
- Location: existing Dubai Islands record.
- Official developer page: https://beyonddevelopments.ae/Projects/shione/
- Official BEYOND customer portal: https://customer.beyonddevelopments.ae/guest-properties/a1WPs00000KnlBxMAJ
- BEYOND's own page describes 603 residences, 24 signature 3/4-bedroom duplex residences, 1–4-bedroom layouts, two buildings (G+21 and G+20), beachfront Island B within the SIORA masterplan, and 2030 completion. Its customer portal lists anticipated completion in December 2030 and 1/2/3/4 BR categories.
- A same-name DLD-data index at https://www.mitchellscommercialrealty.com/off-plan/shione lists DLD Project 4501 as registered to **Lunai Real Estate Development L.L.C**, 618 units, Palm Deira. This does **not** match the BEYOND official page's named developer and 603-residence scheme. Therefore DLD Project 4501 was deliberately NOT attached to BEYOND SHIONE. No exact BEYOND-specific DLD project number has been independently established.
- Stored `rera_number=NULL`, `active=false`, `verified=false`, no prices, no numeric areas, no hero image and no inventory. Three source rows record BEYOND's official page, its official customer portal, and the same-name DLD identity collision. Keep private until the correct DLD registration, specific available unit and total quotation, and approved media permissions are verified.

## Existing Mumbai project enriched: Mayfair Aranya

- Existing UUID: `892deec7-011f-4c1b-8055-73738b088ff9`, RERA `PR1180002601441`.
- Linked existing developer entity Mayfair Housing.
- Official corporate portfolio: https://mayfairhousing.com/OnGoing.html lists Mayfair Aranya in Andheri West and links directly to https://mayfairaranya.com/.
- Official project page markets 2 and 3 BHK; lists 2 BHK 745 sq.ft carpet and several 3 BHK wing/type variants from 1,091–1,174 sq.ft carpet (including 1,107 and 1,160 sq.ft layouts).
- Page explicitly labels visual assets as “Artist's Impression”; no image was copied to Way2Paisa or promoted to hero/gallery. Current flat-specific stock and complete quote remain unverified.
- Two source rows added; existing project remains private and no numeric price/inventory was added.

## Other candidate/source screening

- Godrej Bandra Bay Phase 3 registration PR1181012601786 is represented in the existing Godrej Bandra Bay project record; no duplicate phase project was inserted. Godrej official page lists 4 BHK, price/area available on request and possession Oct 2033, but does not provide a current unit offer or phase-specific allocation.
- Mayfair Aranya was already in the database; enriched rather than duplicated.
- Emaar Greencrest, Grove Ridge, Fior 1, Valia and other launches checked in the preceding continuation already have records. No duplicates added.
- The BEYOND Shione DLD 4501 collision illustrates why the project name alone is insufficient to assign the registry number.

## Production verification

- New Rashmi Avenue detail URL: HTTP 404.
- New SHIONE detail URL: HTTP 404.
- Existing Mayfair Aranya private detail URL: HTTP 404.
- Production sitemap: HTTP 200; 693 total locations and exactly 683 `/projects/` URLs.
- Neither new private project appears in the project sitemap.

## Release safeguards

- No existing published project unpublished.
- No previously stored selling price overwritten.
- No unit-level inventory created for the two new candidates.
- No third-party imagery used.
- No developer emails sent.
- No GoDaddy redeploy performed.
