# Men's College Lacrosse Recruiting Packet

**Current Release:** `v1.5.1` *(Playbook & Workbench `v1.5.1`)* · **Last refreshed:** Dec 26, 2026 · **Next scheduled refresh:** Jan 1, 2027 *(monthly on the 1st)*

A free, independent, community-built recruiting packet for players and families covering **NCAA D1, D2, D3, NAIA, and MCLA** (**602** active programs total).

## What's Inside

- **`index.html` — The Playbook:** Open in any browser (or add to your phone's Home Screen for offline field use) for the interactive "You Are Here" action finder, shareable URL presets (`?grad=2029&season=winter&div=D3`), 6-step recruiting flow chart, validated coach-contact cycle, "Have You Done These Things?" checklist, division rules & calendars (including the Aug 1, 2026 NCAA D1 men's contact rule change), highlight reel checklist, 7 copy-paste email/call templates, and interview question bank.
- **`02_Lax_Recruiting_Tracker.xlsx` — The Workbench:** Enter your Home State, Budget, Distance, Min Acceptance Rate, SAT/GPA, Graduation Year, and Club/HS Coaches on the `Start Here` tab. All 602 active programs auto-score on Cost, Distance, Academic Tier (`Safety` / `Fit` / `Stretch`), **Commit Status (RAG)**, **Roster Geography** (`National` / `Regional` / `Local` + live `Your State on Roster?`), and Overall Fit (`★ Great Fit` / `~ Check / Stretch` / `✗ Not a Fit`), automatically populating your `Target Schools` tab.

## No Syncing Required

The Playbook and The Workbench are designed as companions that do **not** feed data back and forth:
- **The Playbook** is stateless reference (checkboxes save only in your browser).
- **The Workbench** is your single permanent family record.

Keep both files in the same folder when saving locally so the download links in The Playbook work seamlessly.

## Versioning Policy

This packet uses `vMAJOR.MINOR.PATCH` versioning so families know whether to re-download the workbook:

- **Major (`v2.0.0`):** Annual recruiting-season rollover (new NCAA/NAIA/MCLA year, annual College Scorecard / CDS GPA refresh, or major rule overhaul) or structural Excel changes (moved columns/tabs) where starting from a fresh copy is recommended.
- **Minor (`v1.4.0`):** New Playbook sections or interactive features, scoring/Step Matrix logic changes, new rubric tables, or workbook capacity/column additions.
- **Patch (`v1.4.3`):** Scheduled 1st-of-the-month data refreshes (commit counts, polls/records, dead periods), wording/typo fixes, disclaimer updates, or broken-link fixes.

## Changelog

- **`v1.5.1` (Dec 26, 2026):** Closed major data blind spots in The Workbench and cleaned up 3 inactive/closed programs (`605` → `602` active programs: 78 D1, 82 D2, 239 D3, 30 NAIA, 173 MCLA; removed Concordia University-Chicago, Asbury University, and Lourdes University): filled all **7 missing Base COA** figures (`602/602`, 100%), Simon Fraser's Canadian metadata, and **11 open-admission acceptance rates** (`601/602`, 99.8%); expanded **2026 W–L records** from `193` to **`596/602` (99.0%)** across all five divisions; refreshed **Inside Lacrosse D1 commit counts** (`34/78` for 2027, `59/78` for 2028); and added **17 verified D1 GPAs** (`56/78` D1; `236/602` total) plus all **7 missing D1 SAT scores** (`78/78`, 100%). Updated The Playbook counts and sources to match.
- **`v1.5.0` (Dec 26, 2026):** Added the **Roster Geography Map** across **598 of 605 active programs (98.8%)** in The Workbench (`All Lax Schools` cols `AF–AH` + hidden `AI`: `Recruiting Footprint`, `Top Roster States`, and live `Your State on Roster?`; plus `Target Schools` auto-lookup cols `N–O` placed after family-entry columns so nothing shifts); removed **19 closed, discontinued, or non-men's-lacrosse entries** from the directory (`624` → `605` active programs: 78 D1, 82 D2, 241 D3, 31 NAIA, 173 MCLA); fixed University of Michigan's website URL (`umich.edu`); and updated The Playbook Section 3 counts, Fit Verdict note, and Roster Geography callout (including single-season snapshot caveats). Roster geography is strictly informational and never triggers `✗ Not a Fit`.
- **`v1.4.3` (Dec 26, 2026):** Added a **Quick DIY Check: Does That School Recruit Out of State?** callout under the Fit Verdict rubric in Section 3 (explaining how to scan a program's online roster for home states while accounting for in-state tuition and self-selection; Workbench unchanged at `v1.3.0`).
- **`v1.4.2` (Dec 26, 2026):** Added **Should You Pay for IMLCA (SportsRecruits) Pro?** guidance in Section 5 covering Free ($0) vs. Pro features, checking club inclusion first, skipping middle school/freshman year, and when paying out of pocket makes sense (Workbench unchanged at `v1.3.0`).
- **`v1.4.1` (Dec 26, 2026):** NCAA coach-perspective polish on The Playbook (Workbench unchanged at `v1.3.0`): updated the D1 scholarship table cell to lead with the House Settlement 48-player roster limit / school-dependent funding; softened the D1 Reality Check to distinguish fast-filling top-tier D1 from mid-major D1 programs recruiting into junior winter/spring; renamed Template #2 from "Monthly Update" to **Milestone / Seasonal Update** (~3–4×/yr) and added guidance to email the **Recruiting Coordinator / Assistant Coach**; added **full unedited game film** guidance and cleaner opponent/event labeling; clarified **IMLCA (SportsRecruits)** and rising-senior summer (July–Aug) D3 pre-read timing.
- **`v1.4.0` (Dec 24, 2026):** Added GitHub Pages & sharing upgrades to The Playbook (The Workbench is unchanged at `v1.3.0` — no need to re-download Excel): shareable URL presets (`?grad=`, `?season=`, `?div=`) with a one-click **Copy Link to This View** button; offline "Add to Home Screen" PWA support (`manifest.json` + network-first `sw.js`); Coach's Recruiting Binder social share card (`og-card.png`), PWA icons (`icon-192.png`, `icon-512.png`), SVG favicon, and `404.html`; structured GitHub Issue templates; automated monthly broken-link checker and `v*` tag offline-ZIP Release GitHub Actions workflows; plus cookieless GoatCounter analytics.
- **`v1.3.0` (Dec 24, 2026):** Redesigned The Playbook in a crisp **Coach's Recruiting Binder** layout (pure white, black rules, yellow highlighter accents, zero SaaS cards) with mobile-stacked 6-step flow, scroll-spy sticky nav, and Open Graph link-preview tags; added **High School Coach** fields (`Start Here` §6), **Coach Connection?** dropdown (`Target Schools` col J), and a row-shift safety warning on `Target Schools`; unified all **7 templates** (adding Campus Visit Request to Playbook and Sideline Intro + Club/HS Coach Check-In + own-voice warning to Workbench); fixed NCAA D3 Eligibility Center wording, checklist step alignment, schedule/thank-you timing consistency (`5–7 days` / `24 hrs`), default grad year (`2029`), and leftover old phrasing.
- **`v1.2.1` (Dec 24, 2026):** Added visible **Free for Families · Not for Resale** notices to The Playbook and The Workbench, plain-English allowed vs. prohibited commercial-use terms in `LICENSE` and `README.md`, and source/metadata anti-theft attribution notices (keeping CC BY-NC-SA 4.0).
- **`v1.2.0` (Dec 24, 2026):** Synced a reality-based monotonic 12×5 Step Matrix (`D1 ≥ D2 ≥ D3 ≥ NAIA ≥ MCLA`) across both The Playbook and The Workbench (`_RefData` + `Start Here` + `Checklist & Flow`), set D1 Junior Winter/Spring to Step 6, reframed Step 4 as **Narrow List & Get Evaluated (Smartly)**, made all 6 Playbook step cards clickable/tappable with an interactive detail panel, added **Club & HS Coach** coordination and staff-relationship guidance, and documented the Major/Minor/Patch versioning policy.
- **`v1.1.0` (Dec 23, 2026):** Added own-voice / no-AI-written-emails template guidance, plain-English **Overall Fit Verdict** rubric in both The Playbook and The Workbench (`Start Here` §7 + `All Lax Schools!T4` hover note), bumped `Target Schools` cap from 100 → 250 rows with `★ Great Fit` ranked before `~ Check / Stretch`, replaced public email footer with GitHub Issues (monthly review), and added the As-Is Free Resource & rapid commitment-data currency disclaimer.
- **`v1.0.0` (Dec 23, 2026):** Initial public release — 624-school directory, College Scorecard (Nov 2, 2026), 222 CDS C12 GPAs, 2026 USILA/NAIA/MCLA polls & records, Club Tier dropdown, dynamic Commit RAG status (with RAG-gated Overall Fit Verdict), validated coach-contact cycle, dynamic Step 5 per pathway, and CC BY-NC-SA 4.0 license.

## Sources & Independence

Built from public primary sources: NCAA.org / NCAA Eligibility Center, PlayNAIA.org, MCLA.us (directory & 2026 standings), USILA.org (2026 final coaches' polls), NAIA.org (2026 final poll), 2026 team W–L standings (596/602 active programs), 2025–26/2026–27 official team rosters (595/602 active programs), the U.S. Dept. of Education College Scorecard (Nov 2, 2026), and Common Data Set (C12) / official university admissions profiles compiled via [College GPA Report 2026](https://gpacalculator.net/college-gpa-report/) and institutional CDS filings (236 schools populated; remaining schools left blank for manual entry).

External live trackers are linked for reference only (not republished):
- [LaxNumbers.com](https://www.laxnumbers.com/current-rankings/college) — computer ratings (manual-paste column `Z`)
- [RecruitPlan](https://www.recruitplan.com/ranking/clubs/men) — club placement rankings & class commit splits
- [Inside Lacrosse](https://www.insidelacrosse.com/recruiting/m/2028/commitments) — live D1 commitment counts

Not affiliated with or endorsed by any club, recruiting service, NCAA, NAIA, USILA, MCLA, LaxNumbers, RecruitPlan, or Inside Lacrosse.

## License & Contact

Original structure, formulas, text, and templates are licensed under **[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)**.

- **Allowed:** Players, families, and coaches using or sharing this packet **100% free** with credit.
- **Not allowed:** Selling it, bundling it into paid club dues or recruiting-service packages, white-labeling/rebranding it for a business, or putting it behind a paywall or lead-capture gate.

Spot outdated data or a broken link? Report it on this project's GitHub Issues page (reviewed during monthly refreshes; individual replies not guaranteed).

**As-Is Free Resource:** This guide and tracker are shared free of charge as a general starting point — take them with a grain of salt and verify rules, dates, costs, and fit directly with each school and your coach. Some data (especially commitment counts) changes rapidly, so always check the refresh date above for currency. Hopefully this helps; if it doesn't fit your situation, adapt your own copy (it is not tailored or supported individually).
