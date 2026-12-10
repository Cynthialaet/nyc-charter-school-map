# NYC Charter School Map

**Live map:** https://cynthialaet.github.io/nyc-charter-school-map/
**Data as of:** NYSED reports downloaded December 8, 2026. On December 10, 2026, we checked NYSED again for changes. No charter school records changed. See "Data checks."

## What this is

A map of New York City charter schools and their extra campuses. It helps parents and teachers find schools near them that serve their children's grade levels, and check whether a Success Academy campus is an option.

## Who it's for and what problem it solves

We designed this for parents and teachers who want a quick answer to one question: *Which charter schools near me serve my child's grades, and are any Success Academy campuses an option?* The map is built to answer that question at a glance, without requiring the user to understand complex state education records.

This audience is our assumption. If the map is used by educators or policy staff, it may need additional detail, such as which office approved each school.

## How to use the map

- **Search:** type a school name or street address.
- **Borough:** show schools in one borough.
- **Grade band:** show schools that serve elementary, middle, high, or K–12 grades.
- **Success Academy:** show only Success Academy campuses.
- **Site type:** show main schools only, or include extra buildings.
- **Status:** show open schools, schools that need verification, or schools coming soon.
- **Near me:** sort the list by distance from you. Your browser asks for permission first. Your location is used only for this sort and is not saved or shared. "Clear filters" turns it off.

Hover over, tap, or Tab to the info icons to see a plain-language explanation of each filter. Press Escape to close one.

Every pin can be reached with the Tab key, and Enter opens it. The list below the filters shows the same results as the map, 50 at a time, with "Show more" and "Show all" buttons.

## What the map covers

**Included in v1:**
- School location
- Grades served
- Network (Success Academy or other)
- Status (open, needs verification, or coming soon)
- Site type (main school or extra building)
- "Approximate location" label on pins whose location the state has not confirmed.

**Not included in v1:**
- Enrollment counts (planned for a future version; see "Future ideas")
- Authorizer, which is the office that approved each school (removed for this audience; see "Decisions")
- Test scores, admissions lotteries, and real-time enrollment

## Data sources

| Source | Used for | Date | Trust level |
|---|---|---|---|
| NYSED SEDREF public reports (GIS and accuracy codes; payee, CEO, and physical address; operations contacts and grades; active institutions) | Primary source for all school records, addresses, grades, and coordinates | Downloaded Dec 8, 2026 | Official. **Primary source of truth.** |
| NYSED charter schools directory (Excel) | Year opened, and closure checks | As of Sept 2, 2025 | Official |
| NYSED IMF institutions file | School websites, grade offerings | Downloaded Dec 8, 2026 | Official |
| Success Academy locations page | Coming-soon sites, the Bronx 4 website address, Rockaway Park MS, and a cross-check of Success Academy campuses | Accessed Dec 8, 2026 | Network's own list. **Lower trust than NYSED.** |
| US Census Bureau batch geocoder | Coordinates for addresses missing from NYSED, and a check on approximate pins | Dec 8 and Dec 10, 2026 | Official government service (primary geocoder) |
| OpenStreetMap Nominatim | Coordinates for one address the Census could not match (3002 Fort Hamilton Pkwy) | Dec 8, 2026 | Volunteer-maintained. **Lower trust.** Matched by building name, not street address. |
| homes.com | Not used as a source | Not used | **Not used.** Real estate aggregator. |

**NYSED vs. the Success Academy website:** NYSED is the source of truth. Where the two disagree, we follow NYSED, flag the record on the map, and list it in the exceptions log.

## How the data was joined

- **NYSED files** join on the NYSED Institution ID, a 12-digit number that starts with 800000. The SED (BEDS) code is also in these files and will be the join key for future enrollment data.
- **Success Academy campuses** do not share an ID with NYSED. We matched them by comparing addresses and ZIP codes after normalizing abbreviations (for example, "East" and "E"), then checked school names by hand. **This is fuzzy matching.** Known weak spots: Bed-Stuy 3, whose name suggests Bed-Stuy but whose address is in Queens (not confirmed on the Success Academy website as of December 10, 2026), and Lafayette MS, which the project owner confirmed at 787 Lafayette Ave on December 10, 2026.

## Exceptions and open items

Every exception is listed in `exceptions_log.csv` with its source, decision, and status. The main categories are below.

### Success Academy: NYSED vs. the Success Academy website

NYSED is the source of truth for these records.

**On NYSED's active list but not on the Success Academy website.** These are shown with a "Needs verification" flag. They are excluded from the Success Academy filter until verified.
- Bed-Stuy 3, 63-57 Fresh Pond Rd, Queens
- Myrtle Ave Middle (satellite), 700 Park Ave, Brooklyn

**Not open yet, per NYSED.** NYC 15 (20 Jay St, Brooklyn) and NYC 18 (95 Pine St, Manhattan) were flagged above until December 10, 2026. NYSED gives both an active date of July 1, 2027, which explains why the Success Academy website does not list them. They are now shown as "Coming soon" and included in the Success Academy filter. See "Schools not open yet" below.

**On the Success Academy website but not in NYSED.** Listed in the exceptions log. Shown on the map with a "Needs verification" flag, and excluded from the Success Academy filter until verified against NYSED or NYC DOE records.
- Rockaway Park Middle School, 190 Beach 110th St (grades 5–8, per the Success Academy website). NYSED records show this address is shared with Waterside School for Leadership, a NYC public school.

**Coming soon.** Bensonhurst MS and Laurelton MS are listed as opening or reopening in 2027–28. The only source for these dates is the Success Academy website. Dates will be rechecked before they are relied on. NYC 15 and NYC 18 are coming soon per NYSED (see above).

**Success Academy count.** The map's Success Academy filter shows 59 campuses: 55 open and 4 coming soon (Bensonhurst MS, Laurelton MS, NYC 15, and NYC 18). Bed-Stuy 3, Myrtle Ave Middle, and Rockaway Park are excluded from the filter until verified. Before December 10, 2026, the filter showed 57 because NYC 15 and NYC 18 were flagged for verification. The project owner confirmed the count of 59 on December 10, 2026. We did not confirm the total stated on the Success Academy page, so this README quotes only the count the map shows.

### Schools not open yet

NYSED's GIS file gives eight schools an active date in the future. Seven are shown as "Coming soon" with a data note citing the NYSED date: South Bronx Classical VI (July 1, 2028), Next Generation, Uncommon NYC #1, Achievement First 11, Lamad Arverne Academy, NYC 15, and NYC 18 (all July 1, 2027). Some of their addresses may be temporary or office addresses. The eighth, Minisink Charter School, is excluded from the map: NYSED's only address for it is 353 Broadway, Albany, a placeholder, so it has no real location. Approved by Cynthia Sobral on December 10, 2026. See EX-065 to EX-067 in the exceptions log.

### Locations

- **18 records had no NYSED coordinates** (NYSED recorded 0,0). Their addresses were geocoded: 14 by the Census geocoder (10 exact, 4 non-exact) and 1 by OpenStreetMap, 15 in all. Three more borrowed coordinates from another school at the same address. Non-exact and OpenStreetMap results are marked "verify location."
- **34 records have an accuracy code of 0.0.** The state has not confirmed or corrected their location, so their pins may be off by a block or more. All 34 are labeled "approximate location" on the map. We kept NYSED's point as the source of truth for the 16 records that have one.
- **We checked the 16 of these 34 that have NYSED coordinates against a fresh Census geocoder run.** Nine agree within about 65 meters. The following need review. Each keeps NYSED's point and is labeled "approximate location" on the map:
  - **Success Academy Washington Heights (701 Fort Washington Ave):** NYSED's point is about 17 km from the street address. Verification pending.
  - **Success Academy Rosedale (147-65 249th St):** NYSED's point is about 4.4 km from the street address. Verification pending.
  - **Middle Village Preparatory (6802 Metropolitan Ave):** about 1 km from the street address. Verification pending.
  - **Amber Charter School Inwood (532 W 215th St):** the geocoder found no match. Check the address.
  - **Achievement First North Brooklyn Prep (200 Woodbine St):** the geocoder found no match. Check the address.
  - **South Bronx Classical Charter School IV (757 Concourse Village West):** a non-exact match about 286 meters from NYSED's point. Verification pending.
  - **New World Prep CS East Campus (285 Clove Rd, Staten Island):** a non-exact match about 64 meters from NYSED's point. Verification pending.

  Details are in `claude/approximate-pin-check-2026-12-10.md`.
- **Borough corrections:** three records had a NYSED county code in one borough and a NYSED street address in another. The map uses the street address and adds a data note: NYC 18 (95 Pine St, Manhattan), Lamad Arverne Academy (1060 Clarkson Ave, Brooklyn), and Achievement First Legacy (118-49 Montauk St, Queens). See EX-068.
- **Stacked pins:** 23 map points share a location with another school (for example, several campuses at 101 E 150th St). The map groups them into one pin with a list in the popup.

### Closed and excluded schools

Excluded because they are not in NYSED's active files and have been confirmed closed:
- Explore Exceed Charter School (closed 2024)
- Harriet Tubman Charter School (closed fall 2026)
- Manhattan Charter School II (closed 2026)
- Collegiate Academy for Mathematics and Personal Awareness (closed, per its NYSED profile)
- Harbor Science and Arts Charter School (confirmed not open)
- Primary Hall Preparatory Charter School (located in Erie County, outside NYC)
- Minisink Charter School (not open yet; NYSED's only address is a placeholder in Albany)

**Harriet Tubman Junior Academy** (a satellite of the closed Harriet Tubman school) is still listed as active in NYSED's files. The project owner checked it and kept it on the map as open, with a data note that its parent school closed in fall 2026.

## Data checks

- **Dec 8, 2026:** data downloaded and joined. Before the Dec 10 changes below, 429 rows: 294 charter schools and 135 satellite sites. Of the satellites, 132 come from NYSED (including the Harriet Tubman Junior Academy) and 3 come from the Success Academy website (Rockaway Park and the two coming-soon sites).
- **Dec 10, 2026:** NYSED files re-downloaded and compared with the Dec 8 files. No charter school or satellite records changed in name, address, active date, coordinates, or accuracy codes. The payee file had three field changes (two CCR expiration dates and one CEO email), none of which affect the map.
- **Dec 10, 2026:** approximate-location pins checked against a fresh geocoder run. Details in `claude/approximate-pin-check-2026-12-10.md`.
- **Dec 10, 2026 (QA):** eight schools with future NYSED active dates and three borough mismatches found and resolved (see above). The map now has 428 rows: 293 charter schools and 135 satellite sites. Of these, 416 are open, 9 are coming soon, and 3 need verification.

## Decisions and tradeoffs

- **NYSED as the source of truth.** Where the Success Academy website and NYSED disagree, we follow NYSED and flag the record.
- **Snapshot, not live data.** NYSED publishes nightly, but this map uses a dated download to keep the build simple and reproducible. Updating it means re-running the build with new downloads.
- **Approximate pins kept and labeled.** We kept NYSED's point for the 16 records that have one, and used geocoded points for the 18 that don't. We labeled all 34 unconfirmed points on the map.
- **Authorizer removed.** We removed the authorizer filter because the audience we designed for (parents and teachers) needs to know which schools serve their children, not which office approved them. This decision rests on our assumption about the audience and was approved by Cynthia Sobral on December 10, 2026.
- **Satellite sites included.** Extra buildings of charter schools are shown with a site-type filter so families can see every building where a school teaches.
- **Enrollment deferred.** The enrollment file is not in this project yet, and it would add a filter that the one-hour build cap did not allow.
- **Harriet Tubman Junior Academy kept open.** NYSED lists it as active. The project owner checked it and kept it on the map, with a data note about its closed parent school.
- **Coming-soon sites shown.** Shown with a "coming soon" status, so families can plan ahead. Dates come from NYSED active dates or, for Bensonhurst and Laurelton, only from the Success Academy website.
- **Borough from NYSED's street address.** Where NYSED's county code and its street address disagree, the map uses the street address and adds a data note.

## Limitations

- The data is a dated snapshot and does not update automatically.
- Approximate pins may be off by a block or more. Several are flagged above.
- Closures are based on absence from NYSED's active files and our own checks. We did not open each school's NYSED profile page.
- Coming-soon dates for Bensonhurst MS and Laurelton MS come from one source (the Success Academy website).
- Fuzzy matching may pair a Success Academy campus with the wrong NYSED record. Known cases are listed above.
- No unit tests or automated test suite. Data checks were manual, and browser and accessibility checks are listed in QA.

## Privacy

- "Near me" uses your browser's location to filter results. Your location is not stored, logged, or sent to a server.
- The map does not use cookies, accounts, or analytics (checked in the code on December 10, 2026). Map tiles load from OpenStreetMap and the map libraries load from unpkg.com, so those services receive standard web requests.

## Future ideas

- **Enrollment counts.** Add enrollment from NYSED's "District, Public and Charter School Enrollment" file, joined on the SED (BEDS) code, and add an enrollment filter.
- **Scheduled data refresh.** A daily process that downloads NYSED reports, flags changes, and proposes updates for human approval before anything goes live.
- **QA agent.** A separate review step that checks the code and data for mistakes before each release, such as record counts against the source, missing coordinates, broken links, and label text that doesn't match the data.
- **Program tags.** Dual-language or specialty programs, if NYSED or school pages list them reliably.
- **Transit layer.** showing nearby subway and bus routes.
- **Authorizer as an advanced filter.**, if the audience includes educators or policy staff.
- **Language options.** Translate map into other languages to ensure users who do not speak English or speak English-as-a-second language have equitable access to the the tool. 
- **Branding improvement.** Implement a design system to ensure visual identity is in alignment with Success Academy's brand. 

## How AI was used

- **Tool:** Claude (Claude Haiku 5.5), in Claude's chat interface with the project's documents attached.
- **What AI did:** drafted the data-joining steps, ran the geocoder comparison, wrote the build code and documentation drafts, and drafted the exceptions log and this README.
- **What a person checked by hand:** the Success Academy name and address matches, school statuses, the closure decisions, the pin review, the final build, and this README.
- **Where AI output was wrong and was corrected:**
  - Title-casing turned "150th" into "150Th," which was fixed with a rule for ordinal suffixes.
  - A helper script named `inspect.py` clashed with Python's standard `inspect` module, so it was renamed.
  - An early Dec 10 GIS check reported that Staten Island was missing. The file was re-checked and does contain Staten Island.
  - An earlier note gave the satellite count as 134. The data supports 132 NYSED satellites plus 3 Success Academy website sites (Rockaway Park and the two coming-soon sites).
  - The sandbox initially blocked the geocoding services. The network policy was changed by a person; the AI did not work around the block.
- **Review before submission:** a separate QA pass covering browser testing, accessibility, and data, run by Claude Opus 5.5 in a separate session from the build, plus a manual browser check by Cynthia Sobral. The same session then fixed the issues it found, on a branch that Cynthia reviewed before merging. Results and fix notes are in `QA.md`.

## QA

Full results, findings, and fix notes are in [`QA.md`](QA.md).

- **Review date:** December 10, 2026.
- **Tested:** Chrome (live site); headless Chromium retest of the fixes at 320, 375, 768, 1280, and 1920 px; axe-core 4.10; keyboard; and data counts.
- **Result:** 7 major and 16 minor findings, all fixed. Untested areas are listed below. After the fixes, axe-core reports no violations and there are no console errors.
- **Manual check:** Cynthia Sobral checked the live site in a second desktop browser and on a phone; all 10 checklist items passed (Dec 10, 2026).
- **Known issues:** not every browser on the handover list was tested (see `QA.md`). Screen readers (VoiceOver, NVDA), Lighthouse, and WAVE were not run.

## Updating the data

1. Download the five NYSED SEDREF reports listed in "Data sources." Name each file with the download date.
2. Save the files in the project's data folder.
3. Run the build script to regenerate `data.json` and the exceptions log.
4. Review every change in the exceptions log before publishing.
5. Update the "Data as of" date at the top of this README and the footer date on the map.

## Repository

This repository keeps its full history. Milestone tags mark the major versions of the build. Commit messages describe each change and its reason.
