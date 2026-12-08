# New York City Charter Schools Map

An interactive map of charter schools and their extra buildings ("satellite sites") in the five boroughs of New York City. Built as a hiring exercise. Data as of **December 8, 2026**.

## View the map

Open the GitHub Pages link for this repository. The map loads `data.json` from the same folder, so it must be viewed through the Pages link (not by opening `index.html` directly from disk).

## What the map shows

- **Open locations:** 426 map points (294 charter schools and 132 satellite sites), taken from the state's active school list.
- **Coming soon:** 2 Success Academy middle schools that have announced opening or reopening in 2027–28.
- **Needs verification:** 4 Success Academy records that appear on the state list but not on Success Academy's website. Shown with a yellow marker until confirmed.

Filters: search, borough, grade band, site type, network (Success Academy), authorizer, and status. "Use my location" sorts the list by distance and requires your permission in the browser. Your location is used only on your device and is not saved or sent anywhere.

## Data sources

| Source | What we use it for | Date | Link |
|---|---|---|---|
| New York State Education Department (NYSED), SEDREF public reports | Active charter schools and satellite sites, addresses, GIS coordinates, grade organization, website links | Downloaded Dec 8, 2026 | https://www.nysed.gov/charter-schools/charter-schools-directory |
| NYSED 2025–26 NYS Charter School Directory | Authorizer (SUNY, Board of Regents, NYC DOE), year opened | 2025–26 directory | https://www.nysed.gov/charter-schools/charter-schools-directory |
| Success Academy locations page | Cross-check of Success Academy sites; coming-soon sites; Bronx 4 website address | Checked Dec 8, 2026 | https://www.successacademies.org/locations/ |
| US Census Bureau batch geocoder | Coordinates for 15 records missing from NYSED | Run Dec 8, 2026 | https://geocoding.geo.census.gov/ |
| OpenStreetMap Nominatim | Coordinates for one address the Census geocoder could not match | Run Dec 8, 2026 | https://nominatim.openstreetmap.org/ |

Source hierarchy: NYSED is the source of record for names, addresses, and coordinates. Success Academy's website is used for network cross-checks, coming-soon sites, and a second address for one campus.

## How data was prepared

1. Took every NYSED active institution in the five NYC counties with sub-type "Charter School" or "Satellite Site for Charter Schools."
2. Added authorizer and website from the NYSED directory and charter records. Satellite sites take these from their parent charter school.
3. Converted NYSED grade-organization codes to plain grade bands (for example, "Elementary" → K–5).
4. Matched Success Academy records to the Success Academy website by address and name.
5. Filled coordinates. NYSED coordinates are used where recorded. Where NYSED has none, we used a school at the same address, then the Census geocoder, then OpenStreetMap for one address.
6. Removed schools that closed or no longer appear in the active list (see the exceptions log).

## Definitions

- **Charter school:** the main charter school, as listed in NYSED's active institution file.
- **Satellite site:** an extra building where a charter school also teaches students.
- **Authorizer:** the office that approved the charter and oversees it.
- **Grade band:** based on NYSED's grade organization ("Elementary" = K–5, "Middle" = 6–8, "Senior High" = 9–12, and so on). "Not listed" means the state does not report grades for that site.
- **Open:** on the state's active school list.
- **Coming soon:** announced by the school to open or reopen in 2027–28.
- **Approximate location:** the state's GIS office has not confirmed the pin's position (accuracy code 0.0). Treat as neighborhood-level.

## Known gaps and open items

- **Enrollment:** not shown yet. It will be added as a later layer from NYSED's enrollment file.
- **Closed schools:** Explore Exceed, Harriet Tubman Charter School (and its junior academy), Manhattan Charter School II, and Collegiate Academy for Mathematics and Personal Awareness are excluded. Harbor Science and Arts Charter School is assumed closed and excluded; it is listed in the exceptions log for confirmation.
- **Verification list:** NYC 15, NYC 18, Bed-Stuy 3 (Fresh Pond Road), and Myrtle Avenue Middle are on the state's list but not on Success Academy's website.
- **Rockaway Park Middle School:** listed on Success Academy's website, not on the state's active list. Shares a building with a NYC public school.
- **Grades:** some satellite sites do not report grades in state records.
- **Stacked pins:** 23 locations share exact coordinates with other schools. Their popups list every school at that location.
- **Coordinates:** 16 pins use the state's own coordinates flagged as approximate. Others were placed by the geocoders listed above and are marked in the data.

## Files

- `index.html`: the map and its filters
- `data.json`: all locations, with source and data notes per record
- `exceptions_log.csv`: every data exception and the determination made (audit record)
- `README.md`: this file

## Updating

1. Download the latest SEDREF reports for active charter schools, GIS coordinates, grades, and the NYSED directory.
2. Rebuild `data.json` using the steps above, and update the "data as of" date in `data.json` and this README.
3. Add any new exceptions to `exceptions_log.csv`.

## About the AI assistance

This project was built with Claude, an AI assistant, as permitted for this hiring exercise. The data was prepared and checked against the sources above, and every exception and determination is recorded in `exceptions_log.csv`.
