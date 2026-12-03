# Mumbai/MMR and Dubai continuation — 3 December 2026

## Database baseline and final snapshot

Before this continuation (live Supabase query):
- Total projects: 1,928
- Published: 683
- Private: 1,245
- Published Mumbai/MMR: 487
- Private Mumbai/MMR: 1,150
- Published Dubai: 196
- Private Dubai: 84
- Active published Mumbai/MMR inventory rows: 1,630

After this continuation (live Supabase query):
- Total projects: 1,930
- Published: 683
- Private: 1,247
- Published Mumbai/MMR: 487
- Private Mumbai/MMR: 1,151
- Published Dubai: 196
- Private Dubai: 85
- Active published Mumbai/MMR inventory rows: 1,630

Net: two new private candidate records, one in Mumbai/MMR and one in Dubai. No public count change.

## New Dubai private intake — Chapter 02 by Newbury

- Project UUID: `91dd17d4-f023-4a4a-a9a1-55e7f990e76a`
- Slug: `chapter-02-newbury-al-warsan-4-dubai`
- Developer UUID was created for Newbury Developments.
- Location: existing Al Warsan location.
- Primary developer-owned source: https://newbury.ae/projects/chapter-02/
- Official project page identifies Chapter 02 as the developer's second residential project in Al Warsan 4, Dubai, launched and available for sale, with studio, 1-bedroom and 2-bedroom units.
- Critical source discrepancy recorded: page narrative says 94 total apartments; its metric panel says 84; listed type breakdown (47 studio + 28 one-bedroom + 1 two-bedroom) sums to only 76. Homepage / projects-index price headlines are also inconsistent about whether AED 577,000 is a studio or 1BR start.
- No DLD project registration was captured, no specific currently available unit or full charge schedule, no confirmed handover date.
- Database keeps `active=false`, `verified=false`, RERA null, all numeric price and area fields null, hero image null, and `enrichment_status=needs_enrichment`.
- Two project-source rows now record the developer-owned projects index and dedicated project page. No developer images were copied to customer pages.

## New Mumbai/MMR private intake — Vida Stellaris, Tilak Nagar/Chembur

- Project UUID: `de85e62d-eae8-4b2d-ae76-618f1bac07ba`
- Slug: `vida-stellaris-tilak-nagar-chembur`
- MahaRERA: `PM1180002601618`
- Legal promoter: Prima Terra Estates Private Limited (new inactive legal-promoter record).
- Existing location: Chembur.
- Direct official MahaRERA public view linked from the registration-derived project record: https://maharerait.maharashtra.gov.in/public/project/view/66725
- That official URL returned HTTP 200 but the beta project view was client-rendered and did not expose its fields to text extraction during this audit.
- Two independent registry-derived extracts identify the same registration, legal promoter, mixed-use classification, four building records and 31-Dec-2030 proposed completion:
  - https://deedo.in/mumbai-suburban/chembur/vida-stellaris/
  - https://gharkundli.com/projects/7613
- Vida Realty-branded social post was captured as marketing identity evidence only: https://www.facebook.com/vidarealty1/videos/a-great-address-is-about-more-than-just-where-you-live-it-is-about-everything-th/1116906220982989/
- The record explicitly separates legal promoter (Prima Terra Estates Private Limited) from the Vida Realty marketing brand; their corporate relationship has not been independently established.
- Database keeps `active=false`, `verified=false`, `category=other` (mixed-use), no project price, no numeric area, no hero image and no inventory. Four source rows were recorded, including the official registry view.
- Advertised 2/3 BHK and office references are not used as verified unit inventory or complete registered configuration schedule.

## Existing MMR record enriched — Namo Whispering Bliss

Existing private project UUID: `fd24b821-b87d-460c-b6a5-88d8e1cffeaa`; MahaRERA `PM1180002602118`.

- Added legal-promoter relationship to PARVATI MADHAV REALTY LLP using registry-derived source material.
- Corrected classification to supported schema category `other` (mixed-use).
- Reconciled residential configuration note to 1/2/3 BHK only; did not carry forward a broker/portal 4 BHK claim.
- Recorded registry-derived carpet area ranges: 1 BHK 323–327 sq.ft; 2 BHK 659–989 sq.ft; 3 BHK 1,160–1,178 sq.ft. Shops and offices remain separate.
- Recorded that total registered units and unit types do not indicate current saleable stock.
- Added two source rows: registry-derived legal/use breakdown and Namo Realty-branded launch post. No prices or inventory created.
- Project remains private with no hero media.

## Existing Dubai records rechecked against Emaar pages

### Greencrest, Dubai Hills Estate
- Existing public project UUID: `e320d29e-5536-41fa-834c-9d78997d9084`; DLD Project 4136.
- Current Emaar page: https://www.emaar.com/en/properties/greencrest-at-dubai-hills-estate
- Direct page fetch on 3 Dec 2026 recorded 1/2/3-bedroom apartments, aggregate 20 units available, displayed starting price AED 1,743,888, and published size band 832–1,878 sq.ft.
- This is an aggregate page count, not a unit-level allocation. Existing individually named partner offers retain their own October source dates and are not revalidated by an aggregate count. The official published size band is not presented as legal carpet.
- Added a dated source row and a note clarifying the unit-count/individual-inventory distinction. No inventory prices or rows overwritten.

### Grove Ridge, Emaar South
- Existing public project UUID: `5c700ec1-8fe4-4289-a6c9-de90b1ceee2a`; DLD Project 4200.
- Current Emaar page: https://www.emaar.com/en/properties/grove-ridge-at-emaar-south
- Direct page fetch on 3 Dec 2026 recorded 1–3 bedroom apartments and 3-bedroom townhouses, aggregate 16 units available, starting price AED 2,626,888, and published size band 1,283–2,799 sq.ft.
- Aggregate count does not validate each individual inventory row; exact unit offers retain their own individual source dates. Developer's published unit-area band is not assumed to be legal carpet.
- Added a dated source row and updated the data-quality note; no inventory prices or rows overwritten.

## Duplicate screening and candidates not added
- Emaar's current launch listing includes Greencrest, Grove Ridge, Valia, Fior 1, Golf Trails/Fields/Vale, Vista Ridge, Creek Haven/Bay, Terra Woods, Salva and Serro launches. The sampled records already existed in Way2Paisa; no duplicate records were added.
- Prestige Thane already exists as private; the current third-party pre-launch claims were not independently verified with the developer.
- Chavelle by Imtiaz was not added because a specific official developer project page was not found during this search.
- Maravea Residences was not added due to no official developer source found in the reviewed search.
- Imperial Garden, Mira Road is an older 2023 registration and surfaced with inconsistent project-category/availability context; not treated as a new launch or added to this cycle.
- Mayfair Aranya results did not yield a confirmed developer-owned project page; no addition.
- DLF Westpark phase registration remains represented in existing private records; no duplicate created.

## Production verification
- New Chapter 02 private detail route: HTTP 404.
- New Vida Stellaris private detail route: HTTP 404.
- Live sitemap: HTTP 200; 693 total <loc> entries and exactly 683 `/projects/` URLs.
- Neither new private slug appears in the public sitemap.
- Existing public project count remains 683.

## Operating constraints observed
- No existing project unpublished.
- No previously stored selling prices overwritten.
- No new inventory records entered.
- No developer emails sent.
- No licensed media was added.
- No GoDaddy redeploy performed.
