# Mahindra Marina64 configuration and price correction — 4 December 2026

## Change summary

Updated the existing published Marina64 project record in Supabase from the current Mahindra Lifespaces first-party project page and its Unit Pricing popup.

Project:
- Name: Mahindra Marina64
- UUID: `a99b0ac2-a5a5-47ec-85f3-573230a39801`
- Slug: `marina-64-mahindra-lifespaces-malad-west`
- Public page: https://www.way2paisa.in/projects/marina-64-mahindra-lifespaces-malad-west
- Official source: https://www.mahindralifespaces.com/residential/mumbai-properties/mahindra-marina64/

## First-party facts verified on 4 December 2026

Mahindra's current page states 2 & 3 BHK and a project-level starting reference of ₹2.89 Cr+. Its Unit Pricing popup directly displays:
- 2 BHK: **₹2.89 Cr+**
- 3 BHK: **₹3.99 Cr+**

The official Unit Plan tabs identify three configurations and RERA carpet areas:
- 2 BHK: **734.42 sq.ft.** RERA carpet; EBVT 28.31 sq.ft.; aggregate 762.73 sq.ft.
- 3 BHK L: **991.58 sq.ft.** RERA carpet; EBVT 61.79 sq.ft.; aggregate 1,053.37 sq.ft.
- 3 BHK R: **933.12 sq.ft.** RERA carpet; EBVT 32.94 sq.ft.; aggregate 966.07 sq.ft.

The promoter page separately identifies three phase registrations:
- Phase 1: PR1181012500087
- Phase 2: PR1181012500523
- Phase 3: PR1182022502265

No current numbered apartment, floor, phase-specific allocation or full all-inclusive buyer cost was confirmed. Therefore each displayed inventory row is explicitly labelled **Developer-advertised starting price — confirm current phase/flat availability and final all-inclusive price.** No flat number, floor or phase was invented.

## Supabase changes

- Updated the existing project configuration field to 2 BHK, 3 BHK L and 3 BHK R.
- Set the project-level minimum starting-price reference to ₹2.89 Cr (max left null, because ₹3.99 Cr is a separate 3 BHK configuration starting price, not a project price ceiling).
- Stored the minimum and maximum official plan carpet areas, and a clear source note about the 3 plan values.
- Updated description and SEO title/description with the configuration and advertised starting prices.
- Added three active inventory display rows:
  - 2 BHK | 734.42 sq.ft. | ₹2.89 Cr+
  - 3 BHK L | 991.58 sq.ft. | ₹3.99 Cr+
  - 3 BHK R | 933.12 sq.ft. | ₹3.99 Cr+
- Added source provenance in `project_sources` under `current_official_configuration_price_and_plan_area_20261204`.

Older historical, unsourced and superseded quote rows were not reactivated or overwritten. No project media, hero image, developer logo, floor-plan file or phase mapping was changed.

## Public-page verification

The first post-update reads returned the previous cached page. A direct HTTP header check identified `x-nextjs-cache: STALE` with `cache-control: s-maxage=300`; this matched the 300-second route and Supabase fetch revalidation settings in `app/projects/[slug]/page.js`.

The route then regenerated. Two subsequent direct requests returned HTTP 200 with `x-nextjs-cache: HIT`, and a fresh page scrape confirmed:
- Title: “Mahindra Marina64 Malad West | 2 & 3 BHK from ₹2.89 Cr+”
- Starting Price: **₹2.89 Cr+**
- Configurations: **2 BHK | 3 BHK L | 3 BHK R**
- Carpet area summary: **734.42–991.58 sq.ft.**
- Inventory rows:
  - 2 BHK | 734.42 sq.ft. | ₹2.89 Cr | Confirm Availability
  - 3 BHK L | 991.58 sq.ft. | ₹3.99 Cr | Confirm Availability
  - 3 BHK R | 933.12 sq.ft. | ₹3.99 Cr | Confirm Availability

The production page is now confirmed refreshed. No code change, production deploy, GoDaddy restart or hosting change was required or performed.

## Buyer-facing caution

Prices are promoter-advertised configuration starting references, not a guarantee that a matching apartment remains available or that the figure is all-inclusive. Reconfirm the exact phase, unit number, RERA carpet, floor premium, taxes/statutory charges and final written cost sheet before booking.
