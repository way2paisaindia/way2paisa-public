# Mumbai/MMR and Dubai catalogue continuation — 2026-12-03

## Verified database baseline and change
- Supabase project: dqoxrsywknsgkxrdrxep
- Before: 1,927 projects; 683 published; 1,244 private.
- After: 1,928 projects; 683 published; 1,245 private.
- Published Mumbai/MMR: 487; private Mumbai/MMR: 1,150.
- Published Dubai: 196; private Dubai: 84.
- Active published Mumbai/MMR inventory rows: 1,630.

## New private project
**The Wilds Residences — Dubailand**
- Project UUID: 3d791778-2c63-4f36-8bf5-9028cf522062
- Slug: the-wilds-residences-aldar-dubailand
- Developer UUID: 64125d9c-71e6-4805-b5a5-b321947b169d (Aldar Properties PJSC)
- Existing location: Dubailand (location UUID 617ded92-e2f6-4d9b-a142-a434c70bb7b8)
- Official primary source: https://www.aldar.com/en/news-and-media/aldar-introduces-the-wilds-residences
- Aldar's release dated 18 February 2026 states six mid-rise residential buildings, 740 apartments, 1–3 bedroom apartments and 2–3 bedroom duplexes, within The Wilds masterplan; sales were announced to open on 2 March 2026.
- No DLD project registration, current unit-level release, complete current price, possession date, or licensed project media was verified in this intake. Accordingly, project is active=false, verified=false, no price/area/hero image, enrichment_status=needs_enrichment. One project_sources evidence row added.
- Live detail URL https://www.way2paisa.in/projects/the-wilds-residences-aldar-dubailand returned HTTP 404 as expected for a private record.

## Duplicate / evidence screening
- Prestige Thane already exists as private slug `prestige-thane`; no duplicate was created. The search result located was a third-party broker-style pre-launch page, not official Prestige Group evidence, so it was not used to verify the project.
- Chavelle by Imtiaz was mentioned by a third-party portal as a future launch, but exact official Imtiaz project confirmation was not located in the official project catalogue search. No project record created.
- Aldar official announcement confirms The Wilds Residences as a real Dubai project; no existing matching project record was found before insertion.

## Production checks
- New private project route: HTTP 404.
- Production sitemap: HTTP 200. This audit does not claim a parsed project-URL count from the sitemap response.
- No public project was activated or unpublished. No current prices were changed, no developer emails sent, no hosting redeploy performed.

## Changelog
- Checked Supabase changelog. Recent breaking changes relate to Kotlin and Swift SDK alpha releases; no relevant database SQL change affected this insert.
