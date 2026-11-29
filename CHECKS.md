# CHECKS

These checks were made on 2026-11-29 by a script that reads the files in data/ and every file in this folder. Numbers below are the real output of that script.

## 1. Copies are identical to the source
- national.csv: sha256 c9c8a743c6e525d7..., identical to the file downloaded from the website on 2026-11-29
- by-state.csv: sha256 5dc98fe3c47aeb0b..., identical to the file downloaded from the website on 2026-11-29
- by-state-and-model.csv: sha256 42051f3a0acb09f1..., identical to the file downloaded from the website on 2026-11-29
- by-city.csv: sha256 e425ec344ad996b5..., identical to the file downloaded from the website on 2026-11-29
- by-specialty.csv: sha256 ab8b493c0c9547f7..., identical to the file downloaded from the website on 2026-11-29

## 2. Row counts (data rows, header not counted)
- national.csv: 15 rows
- by-state.csv: 53 rows
- by-state-and-model.csv: 106 rows
- by-city.csv: 1320 rows
- by-specialty.csv: 692 rows

## 3. as_of dates
- national.csv: 1 distinct as_of value, 2026-11-29
- by-state.csv: 1 distinct as_of value, 2026-11-29
- by-state-and-model.csv: 1 distinct as_of value, 2026-11-29
- by-city.csv: 1 distinct as_of value, 2026-11-29
- by-specialty.csv: 1 distinct as_of value, 2026-11-29

## 4. State totals against the national total
- by-state.csv has 53 states and areas. Sum of state clinicians = 18475. national clinicians_tracked = 18475. Difference = 0.
- clinicians_in_unknown_state in national.csv = 0.
- DPC + concierge_and_cash_pay + model_not_determined in national.csv = 3821 + 14654 + 0 = 18475 (national total 18475).
- Type check: physician + nurse practitioner + physician assistant + other = 18475 (clinicians_with_type_recorded 18475).
- Gender check: female + male = 15230 (clinicians_with_gender_recorded 15230). Gender is recorded for 82.4 percent of clinicians tracked.
- Sum of the rounded state shares = 99.9 percent (rounding to one decimal explains any gap from 100).
- States whose share differs from clinicians/total by more than rounding: none
- Rank check (ties share a rank and the next rank is skipped): consistent
- States with an empty clinicians_per_100000_residents: ['PR', 'VI']

## 5. DPC plus concierge_and_cash_pay per state against by-state.csv
- States checked: 53. States that do not match: 0.
- States in model file but not in by-state: none. States in by-state but not in model file: none.
- Sum of state DPC rows = 3821 (national 3821). Sum of state concierge rows = 14654 (national 14654).
- Practice model labels used: ['concierge_and_cash_pay', 'direct_primary_care']. Zero-count model rows present: [('VI', 'direct_primary_care')]

## 6. City file against state totals
- City rows sum to 18475, national total 18475, coverage 100.00 percent.
- States where city rows sum to the state total: 53 of 53.
- Of the city total, 16274 clinicians are in rows for named cities and 2201 are in 'Other cities and towns' rows (11.9 percent in Other).
- States with city rows: 53. States with an 'Other cities and towns' row: 52.
- Named city rows with fewer than 3 clinicians: 0 (the source says only cities with 3 or more get their own row).
- 'Other cities and towns' rows with 0 clinicians: 0.
- Duplicate state and city pairs: 0.
- City rows whose state_name does not match by-state.csv: 0.
- Cities split over more than one row after ignoring punctuation and treating St and Saint, Mt and Mount, Ft and Fort as the same word: 0.
- St. Petersburg, FL: 1 row, St. Petersburg 46.
- Port St. Lucie, FL: 1 row, Port St. Lucie 32.
- Mount Pleasant, SC: 1 row, Mount Pleasant 26.
- St. Louis, MO: 1 row, St. Louis 58.
- New York rows that are parts of New York City or the city itself: ['New York', 'Brooklyn', 'Staten Island', 'Bronx'].

## 7. Specialty file
- Scopes: 54 (United States plus 53 state or area scopes).
- United States rows: 40, sum 18475, national total 18475, difference 0.
- Scopes that are not a state name in by-state.csv: none
- State scopes whose rows sum to the state total: 53 of 53. Different: 0.
- 'Specialty not recorded' rows in the file: 0.
- 'Other specialties' rows: 54. Named specialty rows with fewer than 3 clinicians: 0.
- Duplicate scope and specialty pairs: 0.
- Distinct specialty labels: 40. All of them are shown below.
  Aesthetic Medicine | Allergy and Immunology | Anesthesiology | Cannabis Medicine | Cardiology | Dermatology | Ear, Nose and Throat (ENT) | Emergency Medicine | Endocrinology | Family Medicine | Gastroenterology | General Surgery | Geriatric Medicine | Hematology and Oncology | Infectious Disease | Integrative and Functional Medicine | Internal Medicine | Nephrology | Neurology | Neurosurgery | Obesity Medicine | Obstetrics and Gynecology | Ophthalmology | Orthopedics | Other specialties | Pain Medicine | Pathology | Pediatrics | Physical Medicine and Rehabilitation | Plastic Surgery | Podiatry | Preventive Medicine | Psychiatry | Psychology and Counseling | Pulmonology and Critical Care | Radiology | Rheumatology | Sleep Medicine | Sports Medicine | Urology

## 8. Scan of CSV cells for personal or practice details
- Cells scanned: 10314. Cells flagged: 0.
- Flagged by the pattern but reviewed and accepted as false alarms: ['Sun City Center'] (a real town name that contains the word Center).
- Not accepted: none
- All column names: ['as_of', 'city', 'clinicians', 'clinicians_per_100000_residents', 'metric', 'practice_model', 'rank', 'scope', 'share_of_all_clinicians_percent', 'specialty', 'state_code', 'state_name', 'value']. Column names for personal fields (name of a person, address, phone, email, npi, practice name): none found.
- Longest city labels, for manual look: ['Other cities and towns', 'Gloucester Courthouse', 'White Sulphur Springs', 'Rolling Hills Estates', 'Lutherville-Timonium', 'Washington Crossing', 'San Juan Capistrano', 'Jacksonville Beach']
- Rows with a count of 1 or 2: by-state.csv has 1, by-state-and-model.csv has 3, by-city.csv has 1 and by-specialty.csv has 2. No row names a person.

## 9. Scan of every written file for em dashes, semicolons and leftover placeholders
- Files scanned: .zenodo.json, CITATION.cff, DATASET_CARD.md, LICENSE, README.md, datapackage.json and this file.
- The scan looks for em dashes, en dashes, semicolons, leftover placeholders, the old total and the old date 2026-11-28. The old date is allowed once in README.md and once in DATASET_CARD.md, in the version history table.
- Problems found: 0.

## 10. Second, independent check
- A second check was run on 2026-11-29 by a separate reviewer with its own script, which did not use the first script. It compared the sha256 checksums of the five CSV files with the files downloaded from the website and recomputed every total in sections 2 to 8. It found the same results.
- The second check read README.md and DATASET_CARD.md line by line against the CSV files and against saved copies of the methodology, data downloads, cite and changelog pages. All 15 national values, the file row counts, the version history table and the citation example matched.
- The second check recomputed clinicians_per_100000_residents for the 50 states and the District of Columbia from the U.S. Census Bureau Vintage 2024 state population file (NST-EST2024-ALLDATA, July 1, 2024 estimates). All 51 values match after rounding to one decimal place.
- The second check found one error, an old date in the LICENSE file. It was corrected, and the scan in section 9 now looks for that date in every file.
- The District of Columbia has no Other cities and towns row, because all of its clinicians are in named city rows.
