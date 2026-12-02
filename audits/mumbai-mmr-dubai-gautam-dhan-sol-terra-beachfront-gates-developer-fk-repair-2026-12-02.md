# Way2Paisa — autonomous Mumbai/MMR + Dubai catalogue continuation
**Date:** 2 December 2026 (IST)
**Source database:** Supabase `dqoxrsywknsgkxrdrxep`
**Production:** https://www.way2paisa.in
**Instructions respected:** Mumbai/MMR priority, Dubai intake parallel, exact registration/phase discipline, only genuine stock, no speculative prices and photos, no third-party portal logo on consumer site, no developer emails and no GoDaddy redeploy.

## 1. Actual database additions: four newly staged private projects

### Gautam Dhan — Vile Parle West, Mumbai
- New slug `gautam-dhan-vile-parle-west`; original MahaRERA **P51800080146**. Linked existing developer profile **New India Construction Company**, not a duplicate developer.
- Source: independent project-branded microsite https://gautamdhan.com/ and multiple separately listed real estate catalogue confirmations of identical RERA (Dwello, MagicBricks, Blox). It markets 2/3 BHK and some Jodi plans and **project-wide starting ₹3.70 Cr*** but does **not** provide a promoter-identified presently available apartment number with legally registered carpet and inclusive binding cost. Although microsite self-labels "Official", its relation to the original legal promoter's approved online channel is not independently proven; its images are not licensed for Way2Paisa merely by being downloadable.
- Possession marketed June 2027 versus microsite RERA Dec 2027 versus separate secondary Sep 2028. Do not assert a binding date until original registered latest certificate and developer agreement are verified.
- **Private, no active inventory, price null, hero null, no invented coordinates**.

### SOL Terra Gardens — Jumeirah Village Circle District 11, Dubai
- New slug `sol-terra-gardens-jvc-district-11`, linked genuine JVC locality and now-linked inactive **SOL Properties Dubai** original developer profile.
- First-party https://solproperties.ae/sol-terra-gardens/ and https://solproperties.ae/properties/ clearly confirm the project name, **studio / one-bed + study / two-bed + study**, and **about 30,000 sq.ft of planned amenities**. Independent Dubai December 2026 launch calendar quotes "1 Dec 2026 from AED 750,000" but **no currently offered DLD-registered named unit, registered floor plan, complete SPA cost or DLD project number** can be established from current first-party page. Keep the starting price as non-binding internal research only.
- Company's imagery includes different original project alt-text references to SOL Levante, so no safe to-copy project photos or logo in Way2Paisa. **Private, price/hero null, no active stock.**

### Dubai South Beachfront Gates, Tower 1
- New slug `dubai-south-beachfront-gates-tower-1`, separate **DLD Project 3377**, developer-marketed under original Dubai South Properties. Developer registered legal entity attribution is drawn from DLD-derived sources; original developer https://www.dubaisouth.ae/en/newsroom/dubai-south-launches-beachfront-gates-caters-to-huge-demand-for-apartments-in-the-area confirms master Beachfront Gates.
- Original master launched **February 2025**, not December 2026. Original source says two towers, 227 dwellings and that initial sale release focused on Tower 2; independent DLD-derived registration https://tryhp.app/projects/dubai-south-beachfront-gates/beachfront-gates-1 gives Tower 1 project 3377 and a **December 2026 registered completion target**, not actual OC/handing over. No assertion of currently available Tower 1 stock from old master numbers; phase totals differ in secondary sources.
- **Private, no known unit, signed AED quote, possession guarantee or media licence**.

### Dubai South Beachfront Gates, Tower 2
- New slug `dubai-south-beachfront-gates-tower-2`, distinct **DLD Project 3379**, same original developer and Dubai South locality.
- Dubai South original February 2025 announcement marketed Tower 2 with **157 homes** within the two-tower 227-unit development. Independent DLD-derived https://www.mramlak.ae/dubai-developers/dubai-south-properties records Tower 2 as 3379 with phase totals that differ from initial developer marketing. **Neither 2025 original unit count nor 2026 historical registration proves currently free-sale units on 2 Dec 2026**, and original registered December 2026 target does not prove actual handover. No historical quote assigned to Tower 2 current units.
- **Private; no unverified DLD flat number, AED price or photos.**

## 2. Critical guardrail correction during intake
- Initial generic SQL duplicate test `p.rera_number ILIKE '%3377%'` erroneously matched unrelated **Maharashtra** project `Avora Tetris Hill View` RERA **P99000053377** when testing Dubai Tower 1 DLD 3377. That caused an initial harmless omission of Tower 1 (it DID NOT modify the other project).
- Fixed by rechecking with **exact, market-scoped DLD registration** `p.market='Dubai' AND p.rera_number='DLD Project 3377'` plus canonical slug and project name. Tower 1 was then independently inserted, audited and verified. Unrelated MMR `Avora Tetris Hill View` untouched. Do NOT compare DLD and MahaRERA identifiers by short numeric suffix.

## 3. Data-integrity repair found during post-insert validation: 12 developer relationships
- When creating an **inactive developer** and a **private project** in the *same* PostgreSQL `WITH INSERT...RETURNING` statement, the project subquery reading the base developer table could not see that row within the same SQL snapshot. Some recent projects therefore had `developer_id=NULL`, even though the independent legal developer record was created successfully. This is a **data-quality bug**, not missing registered developer research.
- Audited **19** known recent project ↔ developer slug pairs against actual database IDs, identified **12** null relationships (all private/unverified), and performed a second guarded SQL update **only for exact known project slug+developer slug pairs**, `developer_id IS NULL`, `active=false`, `verified=false`, `market in Mumbai/MMR/Dubai`, no active inventory.
- **12 linked successfully, 12 project_sources evidence records**, no public user/price/image changes. Rechecked: **12 mappings correct, 0 mismatches**.
- Records repaired: Avhad Millate—Hrub Infra Projects; H. Rishabraj Aranya—Rishabraj Estate Developers; Amrut Greens—Kuldeepak Construction; Godrej Downtown Avenue Phase 9—Godrej Housing Projects; Shiv Vatika—Sky Heights Infrastructure; Prestige Point—Jay Maa Builders & Construction; Swastick Angarika—Angarika Swastick Infra; Izel—Zoya Developments; Eltiera Views—Ellington Properties; YIGO LUXE—YIGO Developments; SOL Terra Gardens—SOL Properties; Beachfront Gates Tower 2—Dubai South Properties.
- At least 7 additional recent project pairs were already correctly linked; they were left untouched. **Recommended permanent pattern:** insert new developer first in one SQL statement, then insert project with second SQL statement after transaction visibility, or have the insert read developer IDs directly from modifying CTE `RETURNING` (never subquery base developer table created in same statement). Add a validation query for null developer_id before marking a batch complete.

## 4. Two already-private Mumbai projects improved, no duplicate
- **Supreme ArtHouse, Bandra West** UUID `2931bfb2-3aff-494e-9c65-50e12e3935af`, MahaRERA **P51800077967**. Developer original live first-party page https://www.supremeuniversal.com/residential-property/mumbai/perry-cross-road/supreme-arthouse/ confirms Perry Cross Rd/Pali Hill and **By Invitation Only**. Replaced missing private `overview_source_url` with canonical original developer page, improved description and `enrichment_status`; no generic 3/5BHK market claim promoted to exact available legally defined apartment, no building image copied.
- **Chandiwala Pearl Providence, Jogeshwari West** UUID `0d75de73-bc68-4407-a93c-2f109aa8a171`, MahaRERA **P51800078143**, company first-party https://chandiwalacorp.com/ portfolio explicitly names Pearl Providence. Replaced older generic corporate About source with original portfolio and clarified standalone sales microsite is not independently proved a promoter-authenticated live unit-offer or media license. Existing project remains private.
- Both received dated separate source evidence entries.

## 5. Final database and production checks
- Supabase: **1,927 projects total**, **683 published**, **1,244 private**.
- **Mumbai/MMR published 487, private 1,150**; **Dubai published 196, private 83**.
- Active public price-example inventory unchanged: **1,630 Mumbai/MMR**, **690 Dubai**; **0** active private MMR/Dubai inventory.
- Previously published MMR with no active inventory **18**, without hero **13**.
- **4** new project source notes plus **12** developer FK repair notes plus **2** source enrichments on existing private Mumbai listings = **18 new evidence records**.
- **4 new private projects**, **2 new inactive developer profiles**, **2 existing private projects enriched**, **12 existing private developer links repaired**, **0 newly published projects**.
- Production read-only GET of `/properties?market=Mumbai`, `/properties?market=Dubai` returned **HTTP200**. Four new private project URLs each returned **HTTP404**, proving no unsupported buyer-facing sale offers were leaked.
- **Sitemap cache observation:** one initial response `/sitemap.xml` showed **682** `/projects/` loc entries, x-nextjs-cache **STALE**, despite 683 published in database. A subsequent independent direct read returned **683** project URLs with cache **HIT** (matching authoritative SQL) — discrepancy was transient across cache generations and did not require a GoDaddy deploy. Do not claim that 682 was persistent or that a specific published project was deleted.
- No existing public selling prices overwritten, no project unpublished, no emailing developers, no GoDaddy deploy and no unauthorized photos imported.

## 6. Next actual public publication gates
For each private project, independently verify a current *developer/mandated seller released named unbooked flat*, matching statutory floor/unit carpet or internal/balcony area, complete dated INR/AED legally payable cost, original phase/seller and valid DLD/MahaRERA, exact registered site and commercial image reuse approval. Only then run guarded project+inventory activation and check public project HTTP200 and sitemap count increments.
