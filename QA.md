# QA: NYC Charter School Map

**Review date:** December 10, 2026 (Eastern time)
**Reviewer:** Claude Opus 5.5, in a separate session from the build. Cynthia Sobral checks a second browser by hand.
**Build reviewed:** commit `23a2656` on `main`. The live GitHub Pages files were byte-identical to that commit (SHA-256 match for `index.html` and `data.json`).
**Fixes:** branch `qa-fixes-2026-12-10`, merged to `main` through PR #2 on December 10, 2026. Code fixes were made with the owner's approval. Data changes follow the owner's decisions recorded in `exceptions_log.csv` (EX-065 to EX-069).

## Summary

| | Before fixes | After fixes |
|---|---|---|
| Major findings | 7 | 0 open |
| Minor findings | 16 (2 found during the fixes) | 0 open; untested areas listed under "Not covered" |
| axe-core 4.10 violations (WCAG 2.2 AA + best practice) | 1 (no `main` landmark) | 0 |
| Console errors | 0 | 0 |
| Horizontal scrolling at 320 px (400% zoom) | No, but the filters were trapped in a 25 px box | No; filters, map, and list stack and the page scrolls |

**Pass criterion** (no open blocker or major findings): **met.** The fixes are merged to `main` and live. The post-merge Chrome check passed, and Cynthia Sobral's manual check of all 10 checklist items in a second browser and on a phone passed on December 10, 2026.

## Expected numbers (updated December 10, 2026)

The handover's numbers changed after the owner's data decisions. These are the new targets.

| Check | Before | Now |
|---|---|---|
| Total rows | 429 | **428** (Minisink removed) |
| Charter schools | 294 (Bronx 104, Brooklyn 96, Manhattan 52, Queens 34, Staten Island 8) | **293** (Bronx 102, Brooklyn 95, Manhattan 53, Queens 35, Staten Island 8) |
| Satellite sites | 135 | 135 |
| Open | 422 | **416** |
| Coming soon | 2 | **9** |
| Needs verification / Open - verify | 5 | **3** (Bed-Stuy 3 Fresh Pond Rd, Myrtle Ave Middle, Rockaway Park) |
| Success Academy filter on | 57 (55 open, 2 coming soon) | **59** (55 open, 4 coming soon) |
| Approximate-location pins | 34 | 34 |
| Staten Island rows | 9 | 9 |

Cynthia Sobral confirmed the Success Academy count of 59 on December 10, 2026 (EX-070). The page subtitle now reads: "416 open locations, 9 coming soon, and 3 that need verification…" The data date stays December 8, 2026.

## What was tested

| Area | Method | Result |
|---|---|---|
| Data counts and labels | Python script on `data.json`; filters on the live site | Matched the handover; data issues found (DATA-1, DATA-2) |
| Closed schools and authorizer removal | Text search of every file | Pass |
| NYSED cross-check | `data.json` compared with NYSED's GIS file (active dates, cities) | Found DATA-1 and DATA-2 |
| Chrome, desktop (live site) | Claude in Chrome on the user's computer | Findings below |
| Widths 320×256, 375, 768, 1280, 1920 px | Live page in fixed-size frames (before); headless Chromium (after) | See A11Y-2 |
| Keyboard | Manual in Chrome (before); scripted Tab, Enter, Space, Escape (after) | See A11Y-1, A11Y-4 |
| axe-core 4.10.2 | Live site (before); fix branch (after) | 1 violation → 0 |
| Tiles blocked | Headless retest with tiles blocked | Pins, list, and counts still load |
| Near me | Allow (simulated location), deny (simulated), no response (code path) | Pass after fixes |
| Reduced motion | Headless retest with `prefers-reduced-motion: reduce` | Leaflet zoom, fade, and cluster animations off |
| Load time | Chrome navigation timing, one run | About 2.1 s to the load event |

### Not covered

- Cynthia's manual check covered one more desktop browser and one phone (all 10 items passed), but the browser names weren't recorded. Of Edge, Firefox, Safari (macOS), iOS Safari, and Android Chrome, any not used in that check is untested. Add the names to the table at the end.
- Screen readers (VoiceOver, NVDA). The names, descriptions, and live regions were checked in code and with axe, not by listening.
- Lighthouse and WAVE.
- The fixes were retested in headless Chromium against local copies of Leaflet 1.9.4 and markercluster 1.5.3 (the same versions the page loads). Recheck the live site after the merge.

## Findings and fixes

Severity follows the handover: blocker, major, minor. "Fixed in" names the file changed.

### Major

| ID | Finding | Fix | Fixed in | Retest |
|---|---|---|---|---|
| DATA-1 | **Schools that haven't opened were shown as open.** NYSED gives 8 schools an active date in the future. One, Minisink Charter School, had only a placeholder address (353 Broadway, Albany), so its pin was near Albany. Because of that pin, the map opened zoomed out to most of New York State. | Owner decision: 7 set to "Coming soon" with a data note citing the NYSED date. Minisink removed. Logged as EX-065 to EX-067. | `data.json`, `exceptions_log.csv` | Map opens on NYC; counts match the table above |
| FUNC-1 | **Broken school website links.** 322 of 425 had no `https://`, so they opened as missing pages on github.io. 15 more held a single space and still showed a link. | The page adds `https://` when it's missing and hides blank values. The data is unchanged. | `index.html` | Link goes to `https://www.alcsbronx.org/`; blank values show no link |
| FUNC-2 | **"Open" counts included schools that need verification.** The subtitle said "427 open" and the result count said "5 open" under the Needs verification filter. | The subtitle and count now show open, needs verification, and coming soon separately. | `index.html` | "428 locations shown: 416 open, 3 need verification, 9 coming soon" |
| FUNC-3 | **A list click didn't open the popup when the pin was in a cluster.** | Uses markercluster's `zoomToShowLayer`, then opens the popup. | `index.html` | Popup opens on the first click for 3 clustered schools |
| A11Y-1 | **Info icons failed accessibility.** No focus ring (`outline:none`), the screen-reader name was "i", the tip text lived only in CSS `::after`, Escape didn't close it, and tap wasn't supported. | Icons are now buttons named "About Search" and so on. The tip is a real element linked with `aria-describedby`. It opens on hover, focus, or tap, and Escape or tapping elsewhere closes it. Focus ring restored. Icons moved out of the labels, so fields are named "Search", not "Search i". | `index.html` | Focus, tap (touch emulation), and Escape all pass. The tip stays on screen at 375 px. |
| A11Y-2 | **No reflow at 400% zoom (320×256).** The filter panel shrank to a 25 px scroll box. | At 760 px and narrower, the page becomes one column (filters, map, list, map key) and scrolls as a whole. | `index.html` | 320×256: no horizontal scroll, filters 561 px tall, map 260 px |
| A11Y-3 | **The list couldn't replace the map.** It stopped at 50 of 429 results. | "Show 50 more" and "Show all" buttons. Focus moves to the first new item. | `index.html` | 50 → 100 → 428 items |

### Minor

| ID | Finding | Fix | Fixed in |
|---|---|---|---|
| DATA-2 | Three records had the wrong borough. NYSED's county code and its own street address disagreed: NYC 18 (95 Pine St), Lamad Arverne (1060 Clarkson Ave), and Achievement First Legacy (118-49 Montauk St). | Owner decision: the borough now comes from NYSED's street address, with a data note on each. EX-068. | `data.json`, `exceptions_log.csv` |
| DATA-3 | `_meta.counts` in `data.json` were out of date (428 points, 134 satellites). | Updated to match the records. EX-069. | `data.json` |
| DATA-4 | Exceptions log entry EX-003 still said Harriet Tubman Junior Academy is excluded. | Marked "Superseded by EX-061." | `exceptions_log.csv` |
| DOC-1 | The README said Rockaway Park was "excluded from the map." It is shown, flagged. | Corrected. | `README.md` |
| DOC-2 | The README had three placeholders: the live link, "[Confirm before submitting.]", and "[name the model and reviewer]". | Filled in. The privacy line was checked against the code: no cookies or analytics. Tiles come from OpenStreetMap and libraries from unpkg. | `README.md` |
| DOC-3 | The README called the borough filter "one or more boroughs" and listed distance sorting and tap tooltips as future ideas, though they now exist. | Corrected. | `README.md` |
| FUNC-4 | Rockaway Park ("Open - verify") had no Verify badge. | Badges are now based on status. | `index.html` |
| FUNC-5 | A search with no results showed only "0 locations shown." | Shows "No schools match these filters…" with next steps. | `index.html` |
| FUNC-6 | "Clear filters" didn't turn off "Near me." | It now clears the location, the marker, and the distance sort, and refits the map. | `index.html` |
| FUNC-7 | With no answer to the location prompt, the note said "Waiting…" forever. | After 20 s it says "Still waiting… you can keep using the filters." | `index.html` |
| A11Y-4 | List items didn't respond to Space. Focus didn't move into the popup or come back when it closed. Escape didn't close the popup. | Items are real `<button>`s. Focus moves into the popup, Escape closes it, and focus returns to the list item or pin. | `index.html` |
| A11Y-5 | Map pins couldn't be reached with the keyboard (a known gap in the handover). | Pins and clusters can be reached with Tab, each with a spoken name (for example "Brooklyn Prospect … 181 Livingston St, open, approximate location"). Enter opens a pin or zooms into a cluster. Each pin has a 24 px target. | `index.html` |
| A11Y-6 | Status was shown by pin color alone, and two pin colors were below 3:1 (coming soon 2.4:1, needs verification 2.1:1). | Coming soon is a hollow ring, needs verification shows "!", and stacked pins show a count. Colors are darker, and the map key matches. | `index.html` |
| A11Y-7 | Missing `main` landmark (axe), a broken `label for="network"`, and a "Near me" label tied to nothing. | Added `<main>`; Network and Near me use plain text labels. The location button is described by its status note. | `index.html` |
| A11Y-8 | Leaflet animations ignored reduced motion. | Zoom, fade, marker, and cluster animations are turned off when reduced motion is set. | `index.html` |
| A11Y-9 | The Leaflet attribution link looked like plain text (axe, after the first fixes). | Underlined. | `index.html` |

## Retest log (fix branch, headless Chromium)

- Counts: 428 rows; 416 open; 3 need verification; 9 coming soon; 135 satellites; Staten Island 9; charter schools by borough 102 / 95 / 53 / 35 / 8.
- Success Academy filter: 59, with none needing verification.
- Searches: "Brooklyn Prospect" returns 6. "101 E 150th" returns 3, and the stacked popup lists all 3.
- Status filters: verify 3, coming soon 9, open 416.
- Near me: allow sorts the list by distance (nearest school 0.0 mi); deny shows "Location permission was not given…"; Clear filters undoes it.
- Keyboard: Tab reaches the info buttons, every filter, the list, pins, and clusters. Enter or Space opens popups. Escape closes tips and popups, and focus returns.
- axe-core: 0 violations. Two contrast items are left for manual review because the text sits over the map.
- No JavaScript errors. With tiles blocked, pins, the list, and counts still load.

## Manual checklist (for Cynthia, and for a recheck after merging)

Use a private window, so nothing is cached.

1. The map opens on New York City, not New York State. The subtitle says 416 open, 9 coming soon, 3 need verification.
2. Turn on Success Academy only: 59 locations, and none show "Needs verification."
3. Search "Brooklyn Prospect" (6 results), then "101 E 150th" (3). Click the result; the popup lists all 3 schools.
4. Click any list item while zoomed out. The popup opens on the first click.
5. Open a popup and click "School website." The school's real site opens in a new tab.
6. Tab through the page from the top: every info icon shows its tip with a visible focus ring, and Escape closes it.
7. On a phone, tap an info icon (the tip opens), then tap elsewhere (it closes). Scroll the page: filters, then map, then list, with no sideways scrolling.
8. "Use my location": try allow and block. Then "Clear filters" removes the distance sort.
9. Search "zzzz": the "No schools match" message appears.
10. Browser zoom at 200% and 400% on a laptop: the layout stacks and nothing scrolls sideways.

Record each browser and device you check, with pass or fail, in the table below.

| Browser and device | Checked by | Date | Result |
|---|---|---|---|
| Chrome (desktop, live, before fixes) | Claude | Dec 10, 2026 | Findings above |
| Chromium (headless, fix branch) | Claude | Dec 10, 2026 | Pass |
| Chrome (desktop, live site after merge, commit `67803c1`) | Claude | Dec 10, 2026 | Pass: map opens on NYC; 428 rows; subtitle 416 / 9 / 3; Success Academy filter 59 with none needing verification; searches 6 and 3; stacked popup lists 3; first-click popup from the list; school link `https://`; Escape closes popups; info buttons named; 47 focusable pins and clusters at the start view; no console errors |
| Second desktop browser and a phone (live site after merge; browser names not recorded) | Cynthia Sobral | Dec 10, 2026 | Pass: all 10 manual checklist items |
