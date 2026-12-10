# NYC Charter School Map

**Live map:** [link to GitHub Pages site]
**Data as of:** NYSED reports downloaded December 8, 2026. On December 10, 2026, we checked NYSED again for changes. No charter school records changed. See "Data checks."

## What this is

A map of New York City charter schools and their extra campuses. It helps parents and teachers find schools near them that serve their children's grade levels, and check whether a Success Academy campus is an option.

## Who it's for and what problem it solves

We designed this for parents and teachers who want a quick answer to one question: *Which charter schools near me serve my child's grades, and are any Success Academy campuses an option?* The map is built to answer that question at a glance, without requiring the reader to understand state education records.

This audience is our assumption. It has not been confirmed with users. If the map is used by educators or policy staff, it may need additional detail, such as which office approved each school.

## How to use the map

- **Search:** type a school name or street address.
- **Borough:** show schools in one or more boroughs.
- **Grade band:** show schools that serve elementary, middle, high, or K–12 grades.
- **Success Academy:** show only Success Academy campuses.
- **Site type:** show main schools only, or include extra buildings.
- **Status:** show open schools or schools coming soon.
- **Near me:** filter to schools near your location. Your browser asks for permission first. Your location is used only for this filter and is not saved or shared.

Hover over (or tap) the info icons to see a plain-language explanation of each filter and each data label.

## What the map covers

**Included in v1:** school location, grades served, network (Success Academy or other), status (open or coming soon), site type (main school or extra building), and an "approximate location" label on pins whose location the state has not confirmed.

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
- NYC 15, 20 Jay St, Brooklyn
- NYC 18, 95 Pine St, Manhattan
- Bed-Stuy 3, 63-57 Fresh Pond Rd, Queens
- Myrtle Ave Middle (satellite), 700 Park Ave, Brooklyn

**On the Success Academy website but not in NYSED.** Listed in the exceptions log. Excluded from the map until verified against NYSED or NYC DOE records.
- Rockaway Park Middle School, 190 Beach 110th St (grades 5–8, per the Success Academy website). NYSED records show this address is shared with Waterside School for Leadership, a NYC public school.

**Coming soon.** Bensonhurst MS and Laurelton MS are listed as opening or reopening in 2027–28. The only source for these dates is the Success Academy website. Dates will be rechecked before they are relied on.

**Success Academy count.** The map's Success Academy filter shows 57 campuses: 55 open and 2 coming soon. The four campuses listed by NYSED but not on the Success Academy website, and Rockaway Park, are excluded from the filter until verified. Earlier notes gave 59 or 60, which counted differently. We did not confirm the total stated on the Success Academy page, so this README quotes only the count the map shows.

### Locations

- **15 records had no NYSED coordinates** (NYSED recorded 0,0). Their addresses were geocoded: 14 by the Census geocoder (10 exact, 4 non-exact) and 1 by OpenStreetMap. Three more borrowed coordinates from another school at the same address. Non-exact and OpenStreetMap results are marked "verify location."
- **34 records have an accuracy code of 0.0.** The state has not confirmed or corrected their location, so their pins may be off by a block or more. All 34 are labeled "approximate location" on the map. We kept NYSED's point as the source of truth for every record.
- **We checked the 16 of these 34 that have NYSED coordinates against a fresh Census geocoder run.** Twelve agree within about 65 meters. The following need review. Each keeps NYSED's point and is labeled "approximate location" on the map:
  - **Success Academy Washington Heights (701 Fort Washington Ave):** NYSED's point is about 17 km from the street address. Verification pending.
  - **Success Academy Rosedale (147-65 249th St):** NYSED's point is about 4.4 km from the street address. Verification pending.
  - **Middle Village Preparatory (6802 Metropolitan Ave):** about 1 km from the street address. Verification pending.
  - **Amber Charter School Inwood (532 W 215th St):** the geocoder found no match. Check the address.
  - **Achievement First North Brooklyn Prep (200 Woodbine St):** the geocoder found no match. Check the address.
  - **South Bronx Classical Charter School IV (757 Concourse Village West):** a non-exact match about 286 meters from NYSED's point. Verification pending.
  - **New World Prep CS East Campus (285 Clove Rd, Staten Island):** a non-exact match about 64 meters from NYSED's point. Verification pending.

  Details are in `claude/approximate-pin-check-2026-12-10.md`.
- **Stacked pins:** 23 map points share a location with another school (for example, several campuses at 101 E 150th St). The map groups them into one pin with a list in the popup.

### Closed and excluded schools

Excluded because they are not in NYSED's active files and have been confirmed closed:
- Explore Exceed Charter School (closed 2024)
- Harriet Tubman Charter School (closed fall 2026)
- Manhattan Charter School II (closed 2026)
- Collegiate Academy for Mathematics and Personal Awareness (closed, per its NYSED profile)
- Harbor Science and Arts Charter School (confirmed not open)
- Primary Hall Preparatory Charter School (located in Erie County, outside NYC)

**Harriet Tubman Junior Academy** (a satellite of the closed Harriet Tubman school) is still listed as active in NYSED's files. The project owner checked it and kept it on the map as open, with a data note that its parent school closed in fall 2026.

## Data checks

- **Dec 8, 2026:** data downloaded and joined. 429 rows: 294 charter schools and 135 satellite sites. Of the satellites, 132 come from NYSED (including the Harriet Tubman Junior Academy) and 3 come from the Success Academy website (Rockaway Park and the two coming-soon sites).
- **Dec 10, 2026:** NYSED files re-downloaded and compared with the Dec 8 files. No charter school or satellite records changed in name, address, active date, coordinates, or accuracy codes. The payee file had three field changes (two CCR expiration dates and one CEO email), none of which affect the map. Staten Island records are present in both files.
- **Dec 10, 2026:** approximate-location pins checked against a fresh geocoder run. Details in `claude/approximate-pin-check-2026-12-10.md`.

## Decisions and tradeoffs

- **NYSED as the source of truth.** Where the Success Academy website and NYSED disagree, we follow NYSED and flag the record.
- **Snapshot, not live data.** NYSED publishes nightly, but this map uses a dated download to keep the build simple and reproducible. Updating it means re-running the build with new downloads.
- **Approximate pins kept and labeled.** We kept NYSED's point for every record and labeled the 34 unconfirmed points on the map, rather than replacing them with geocoded points.
- **Authorizer removed.** We removed the authorizer filter because the audience we designed for (parents and teachers) needs to know which schools serve their children, not which office approved them. This decision rests on our assumption about the audience and was approved by Cynthia Sobral on December 10, 2026.
- **Staten Island included.** All five boroughs are included.
- **Satellite sites included.** Extra buildings of charter schools are shown with a site-type filter so families can see every building where a school teaches.
- **Enrollment deferred.** The enrollment file is not in this project yet, and it would add a filter that the one-hour build cap did not allow.
- **Harriet Tubman Junior Academy kept open.** NYSED lists it as active. The project owner checked it and kept it on the map, with a data note about its closed parent school.
- **Coming-soon sites shown.** Shown with a "coming soon" status, so families can plan ahead. Dates come only from the Success Academy website.

## Limitations

- The data is a dated snapshot and does not update automatically.
- Approximate pins may be off by a block or more. Several are flagged above.
- Closures are based on absence from NYSED's active files and our own checks. We did not open each school's NYSED profile page.
- Coming-soon dates come from one source (the Success Academy website).
- Fuzzy matching may pair a Success Academy campus with the wrong NYSED record. Known cases are listed above.

## Privacy

- "Near me" uses your browser's location to filter results. Your location is not stored, logged, or sent to a server.
- The map does not use cookies or accounts. The map has no analytics. [Confirm before submitting.]

## Future ideas

- **Enrollment counts.** Add enrollment from NYSED's "District, Public and Charter School Enrollment" file, joined on the SED (BEDS) code, and add an enrollment filter.
- **Scheduled data refresh.** A daily process that downloads NYSED reports, flags changes, and proposes updates for human approval before anything goes live.
- **QA agent.** A separate review step that checks the code and data for mistakes before each release, such as record counts against the source, missing coordinates, broken links, and label text that doesn't match the data.
- **Program tags.** Dual-language or specialty programs, if NYSED or school pages list them reliably.
- **Distance sorting** for "near me" results.
- **Mobile-friendly tooltips** that work on tap.
- **Transit layer** showing nearby subway and bus routes.
- **Authorizer as an advanced filter**, if the audience includes educators or policy staff.

## How AI was used

- **Tool:** Claude (Claude Haiku 5.5), in Claude's chat interface with the project's documents attached.
- **What AI did:** drafted the data-joining steps, ran the geocoder comparison, wrote the build code and documentation drafts, and drafted the exceptions log and this README.
- **What a person checked by hand:** the Success Academy name and address matches, school statuses, the closure decisions, the pin review, the final build, and this README.
- **Where AI output was wrong and was corrected:**
  - Title-casing turned "150th" into "150Th," which was fixed with a rule for ordinal suffixes.
  - A helper script named `inspect.py` clashed with Python's standard `inspect` module, so it was renamed.
  - An early Dec 10 GIS check reported that Staten Island was missing. The file was re-checked and does contain Staten Island.
  - An earlier note gave the satellite count as 134. The data supports 132 satellites plus 2 coming-soon sites.
  - The sandbox initially blocked the geocoding services. The network policy was changed by a person; the AI did not work around the block.
- **Review before submission:** a separate QA pass covering browser testing and accessibility, run by [name the model and reviewer]. Results are in the QA section below.

## QA

**Reviewed:** December 10, 2026, by Claude Opus 5.5, acting as a separate reviewer. Cynthia Sobral is checking a second browser by hand.
**Build tested:** live GitHub Pages site. The served `index.html` and `data.json` are identical to commit `23a2656` (SHA-256 match).
**Result:** **Fail, pending fixes.** 6 major findings are open. The pass criterion is no open blocker or major finding.

### Coverage

| Area | How | Result |
|---|---|---|
| Data counts (handover section 4) | Script against `data.json`, and filters on the live site | Pass. 429 / 294 / 135 / 422 / 2 / 5 / 57 / 34 / 9 all match. |
| Closed schools, authorizer removed | Search of every file | Pass |
| Chrome (desktop, current version) | Live site | Tested. Findings below. |
| Widths 320, 375, 768, 1280, 1920 px | Live page in fixed-size frames | 375 to 1920: no horizontal scroll. 320: see A11Y-2. |
| Console errors | Chrome console, fresh load | None |
| Load time | Navigation timing, one run | About 2.1 s to load event |
| axe-core 4.10 (WCAG 2.2 AA + best practice) | Live site | 1 violation: no `main` landmark. Contrast needs manual review. |
| Keyboard | Manual in Chrome | Partial pass. See A11Y-1 and A11Y-4. |
| Edge, Firefox, Safari, iOS Safari, Android Chrome | Not tested by the reviewer | Manual checklist given to the owner |
| VoiceOver, NVDA, Lighthouse, WAVE | Not run | Open |

### Major findings

| ID | Finding | Expected | Actual |
|---|---|---|---|
| DATA-1 | Minisink Charter School is placed near Albany. | The pin is in NYC (the address is listed as 353 Broadway, Brooklyn). | NYSED coordinates are 42.647, −73.750. The map opens zoomed out to show most of New York State. The record's name and website (explorenetwork.org) also don't match. This is a data concern for the owner. |
| FUNC-1 | 322 of 425 "School website" links are broken. | The link opens the school's site. | Values without `https://` resolve on github.io as missing pages, for example `…/nyc-charter-school-map/www.ambercharter.org`. |
| FUNC-2 | The subtitle and result count call needs-verification records "open." | 422 open. | The subtitle says "427 open locations." With the Needs verification filter on, the count reads "5 open." |
| FUNC-3 | Clicking a list item doesn't open its popup when the pin is inside a cluster. | The map zooms and opens the popup. | The map zooms but no popup opens. A second click opens it. The fix is markercluster's `zoomToShowLayer`. |
| A11Y-1 | The info icons have no visible focus indicator and no accessible name or description. | A focus ring, with the tip text announced. | `outline:none` is set. A screen reader announces "i". The tip lives in CSS `::after` and isn't announced. Escape doesn't close it. |
| A11Y-2 | The page doesn't reflow at 400% zoom (a 320×256 viewport). | Filters stay usable. | The filter panel shrinks to a 25 px scroll box (`max-height:45%`), and the map takes a fixed 380 px. |
| A11Y-3 | The list doesn't fully replace the map. | Same results as the map. | The list caps at 50 items ("Showing 50 of 429"). |

### Minor findings

- The README says Rockaway Park is "Excluded from the map." It is on the map, and EX-060 says to keep it there.
- Rockaway Park ("Open - verify") shows no Verify badge in its popup or the list.
- The README still has three placeholders: the live map link, "[Confirm before submitting.]", and "[name the model and reviewer]".
- A search with no results shows "0 locations shown…" with no guidance.
- "Clear filters" doesn't clear "Near me." The list stays sorted by distance.
- "Near me" with no response stays on "Waiting for your permission…". Allow and deny are handled in code but not exercised live.
- List items respond to Enter but not Space, though they have `role="button"`. Focus doesn't move into the popup.
- The page has no `main` landmark (axe). The `label for="network"` points to a missing element. Field names include the "i" (for example "Search i").
- Pin and legend colors are below 3:1 against the panel: coming soon 2.4:1, needs verification 2.1:1. Status is shown by pin color alone, though popups and the list show it in text.
- Leaflet zoom and pan animations ignore `prefers-reduced-motion`.
- `data.json` `_meta.counts` still says 428 points and 134 satellites. These numbers aren't displayed.
- `exceptions_log.csv` EX-003 still says Harriet Tubman Junior Academy is excluded. EX-061 replaced it.
- The README describes the borough filter as "one or more boroughs." It allows one. "Distance sorting" is listed as a future idea but already exists.

### Passed checks (Chrome)

- Each filter alone and in combination. "Clear filters" resets the filters.
- Searching "Brooklyn Prospect" returns 6. Searching "101 E 150th" returns 3.
- The popup at 101 E 150th St lists all 3 schools.
- With the Success Academy filter on, 57 show (55 open, 2 coming soon) and none need verification.
- Approximate-location text appears in popups for flagged records. Pins use a dashed outline.
- The 7 flagged pins and 4 non-exact matches carry verify-location notes.
- The result count is a live region. The map has a labeled region.

## Updating the data

1. Download the five NYSED SEDREF reports listed in "Data sources." Name each file with the download date.
2. Save the files in the project's data folder.
3. Run the build script to regenerate `data.json` and the exceptions log.
4. Review every change in the exceptions log before publishing.
5. Update the "Data as of" date at the top of this README and the footer date on the map.

## Repository

This repository keeps its full history. Milestone tags mark the major versions of the build. Commit messages describe each change and its reason.
