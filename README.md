# State of Direct Care: Counts of Direct Primary Care (DPC), Concierge and Cash-Pay Clinicians Tracked by FindMyDirectDoctor in the United States

Publisher: Find My Direct Doctor LLC. Source: FindMyDirectDoctor Direct Care Database. Data as of 2026-11-29 (November 29, 2026). Version 2026.11.29.

## What this dataset is

This dataset holds counts of the clinicians that the FindMyDirectDoctor Direct Care Database tracks. Most of them are doctors, nurse practitioners and physician assistants. A smaller group of 716 are other clinician types, such as naturopathic doctors, psychologists and therapists. They work in direct primary care (DPC, where patients pay a doctor a regular fee instead of billing insurance), and in concierge and cash-pay care (where patients pay the doctor directly, often for extra access or service). The counts are broken down by state, by city, by specialty (the main kind of medicine a clinician practices) and by practice model.

As of 2026-11-29 the database tracks 18,475 clinicians. This is not a count of every direct care clinician in the United States. A clinician who is not in our database is not counted.

The dataset has counts only. It never contains a clinician name, a practice name, an address, a phone number or an email. No row names a person. A few rows have a count of 1 or 2, because small counts are shown as they are.

Pages on the website that go with this dataset:

- Hub: https://www.findmydirectdoctor.com/direct-care-statistics
- Data downloads: https://www.findmydirectdoctor.com/direct-care-statistics/data
- Methodology: https://www.findmydirectdoctor.com/direct-care-statistics/methodology
- How to cite: https://www.findmydirectdoctor.com/direct-care-statistics/cite
- Changelog: https://www.findmydirectdoctor.com/direct-care-statistics/changelog

The data downloads page on the website is the original source. Copies of this dataset are published on GitHub at https://github.com/fmddoctor/state-of-direct-care, on Hugging Face at https://huggingface.co/datasets/findmydirectdoctor/state-of-direct-care, on Kaggle at https://www.kaggle.com/datasets/findmydirectdoctor/state-of-direct-care-dpc-and-concierge-counts and on Zenodo at https://doi.org/10.5281/zenodo.24663861 (that link always opens the newest version, and this version is https://doi.org/10.5281/zenodo.24663862).

## Files

All five files are in the data folder. They are plain CSV files (a CSV file is a text table with commas between the columns). Every file starts with a header row. Every row has the same as_of date, 2026-11-29.

| File | Rows | Column | What the column means |
|---|---|---|---|
| data/national.csv | 15 | as_of | The date the snapshot was taken, written year-month-day. |
| | | metric | The name of the national number. The 15 names are explained in the table of national numbers below. |
| | | value | The number for that metric. It is a count of clinicians, except for practices, which is a count of practices. |
| data/by-state.csv | 53 | as_of | The snapshot date. |
| | | state_code | The two-letter code of the state or area. |
| | | state_name | The name of the state or area. |
| | | rank | The place of the state when states are sorted by clinicians tracked, from most to fewest. States with the same count share the same rank, and the next rank is skipped. |
| | | clinicians | The number of clinicians tracked in the state. |
| | | share_of_all_clinicians_percent | The state's clinicians as a percent of the national total, rounded to one decimal place. |
| | | clinicians_per_100000_residents | Clinicians tracked for every 100,000 people living in the state, using U.S. Census Bureau Vintage 2024 population estimates (July 1, 2024). It is empty for Puerto Rico (PR) and the Virgin Islands (VI). |
| data/by-state-and-model.csv | 106 | as_of | The snapshot date. |
| | | state_code | The two-letter code of the state or area. |
| | | state_name | The name of the state or area. |
| | | practice_model | Either direct_primary_care (DPC) or concierge_and_cash_pay. Each state has one row for each model. |
| | | clinicians | The number of clinicians tracked in that state with that practice model. A count of 0 is shown as 0. |
| data/by-city.csv | 1,320 | as_of | The snapshot date. |
| | | state_code | The two-letter code of the state or area. |
| | | state_name | The name of the state or area. |
| | | city | The city written on the clinicians' profiles. A city gets its own row only when it has 3 or more clinicians. Smaller cities, and clinicians with no city recorded, are added up in one row named Other cities and towns for each state that has any. City names are joined across common spellings, as the Limits section explains. |
| | | clinicians | The number of clinicians tracked in that city, or in the Other cities and towns group. |
| data/by-specialty.csv | 692 | as_of | The snapshot date. |
| | | scope | Where the count applies. It is either United States (the whole database) or the name of one state or area. |
| | | specialty | The clinician's primary public specialty. A specialty gets its own row only when it has 3 or more clinicians in that scope. Smaller ones are added up in one row named Other specialties. |
| | | clinicians | The number of clinicians tracked with that specialty in that scope. |

### The 15 national numbers in national.csv

| Metric | Meaning | Value on 2026-11-29 |
|---|---|---|
| clinicians_tracked | All clinicians tracked in the database. | 18,475 |
| clinicians_direct_primary_care | Clinicians whose practice model is direct primary care (DPC). | 3,821 |
| clinicians_concierge_and_cash_pay | Clinicians whose practice model is concierge and cash-pay. | 14,654 |
| clinicians_model_not_determined | Clinicians whose practice model could not be determined. | 0 |
| clinicians_in_unknown_state | Clinicians whose state code does not match a state or area we track. They are in the national total but not in any state row. | 0 |
| practices | The number of different open practices that have at least one clinician tracked. | 10,457 |
| clinicians_with_type_recorded | Clinicians who have a clinician type on record. | 18,475 |
| type_physician | Physicians (MD and DO). | 13,480 |
| type_nurse_practitioner | Nurse practitioners. | 2,925 |
| type_physician_assistant | Physician assistants. | 1,354 |
| type_other | Other clinician types, such as naturopathic doctors, psychologists and therapists. | 716 |
| clinicians_with_gender_recorded | Clinicians who have a gender on record (female or male). | 15,230 |
| gender_female | Female clinicians among those with a gender recorded. | 8,008 |
| gender_male | Male clinicians among those with a gender recorded. | 7,222 |
| clinicians_with_telehealth_service_recorded | Clinicians with a published, public record of a telehealth service. This is the number with a telehealth service on record, not the number who offer telehealth. | 2,905 |

Gender is recorded for 15,230 of the 18,475 clinicians tracked, so the two gender numbers do not add up to the national total.

## How the counts are made

This section follows the methodology page at https://www.findmydirectdoctor.com/direct-care-statistics/methodology in simpler words.

- Who is counted. A clinician is counted when their profile is published in the public FindMyDirectDoctor directory and has its own public profile page. A profile that has been merged into another profile or removed is not counted. A clinician means an individual doctor, nurse practitioner or physician assistant. The database also tracks some other clinician types, which are counted in the type_other number and explained under Clinician type below.
- State. A clinician's state is the two-letter state code at the start of the profile code. The database also covers the District of Columbia and US territories where clinicians are tracked, so "states and areas" means all of those places together. Clinicians whose code does not match are in an unknown state group. They are in the national total but have no state page. On 2026-11-29 that group has 0 clinicians.
- City. A clinician's city is the city written on their profile. Capital letters, extra spaces and punctuation are ignored, and St and Saint, Mt and Mount, and Ft and Fort are treated as the same word. We show the spelling used most often. A profile with no city is counted in its state but not in any named city. The methodology page on the website describes this rule in fewer words.
- Practice model. We use the practice model saved on the profile. When it is missing, we use the first letter of the second part of the profile code. A D means DPC and a C means concierge and cash-pay.
- Specialty. A clinician's primary public specialty. A clinician with no primary specialty is counted as Specialty not recorded. The files for 2026-11-29 have no row with that name.
- Clinician type. We use the clinician type on record. For older records with no clinician type, we read the credential letters after the name. MD and DO count as physicians. Credentials such as NP, FNP and APRN count as nurse practitioners. PA counts as physician assistant. Everything else counts as other. A clinician with no type and no credential letters is left out of the type numbers.
- Practices. The number of different open practices that have at least one clinician tracked. A practice marked closed or merged into another practice is not counted. A practice with offices in several states is counted once in the national number and once in each state where it has an office. A clinician with no recorded practice is not in the practice count.
- Telehealth. Shown as a count only, never as a share of all clinicians, because many profiles have no telehealth information yet.
- Fees. Fees are not counted in this dataset.
- Grouping small numbers. Every count is exact, including 0, 1 and 2. To keep the tables easy to read, a city or a specialty gets its own row only when it has 3 or more clinicians. The rest are added up in one Other row. The Other row appears whenever it has at least 1 clinician.

### Limits

- These are not counts of every direct care clinician in the United States. A clinician who is not in our database is not counted.
- A clinician's profile can be out of date.
- Some details are not on record for every clinician. For example, gender is missing for some.
- The methodology page says that every table on the website states, in a sentence under the table, how many of the clinicians tracked the table covers. That sentence is on the website and is not part of these files.
- The numbers are a snapshot taken at one moment, so every number in the files comes from the same moment.
- City names are joined across common spellings. Before counting, we ignore capital letters, extra spaces, periods, apostrophes, hyphens and slashes in a city name, and we treat St and Saint, Mt and Mount, and Ft and Fort as the same word. So St. Petersburg, St Petersburg and Saint Petersburg in Florida are counted in one row. Other differences in spelling are not joined, so a city whose name is misspelled on a profile can still sit in a separate row or inside the Other cities and towns row.
- A part of a large city can have its own row. For example, the New York rows include New York, Brooklyn, Bronx and Staten Island.
- The state and the city come from two different parts of a profile. Because of this, a small number of city rows may sit under a state that the city is not in.
- The number of clinicians per 100,000 residents depends on how many clinicians our database tracks in each state. A higher number does not by itself mean that direct care is more common in that state.

### Checks before publishing

The methodology page says that before a snapshot is published, checks are run, for example that the state numbers add up to the national number. A second, separate count audits each weekly recount without using the numbers from the first count, and the two results are compared. A recount is not published when the two counts disagree, or when the share of clinicians with a state, city, practice model, type or specialty on record drops sharply compared with the week before. If a check or the audit fails, the last good snapshot stays on the site.

The checks that we ran on the files in this package are in CHECKS.md.

## How often it is updated

The methodology page says that the numbers are recomputed once a week and saved as a snapshot. The changelog shows that snapshots can be published more often than that. It has 14 published snapshot dates for the 15 days from 2026-11-15 to 2026-11-29. The website pages always show one snapshot. The changelog shows one line for each date of a published snapshot. If more than one snapshot was saved on the same day, only the latest one is shown.

This package holds the snapshot for 2026-11-29 only. It does not change when the website publishes a newer snapshot.

## Who maintains this dataset

Maintained by Harsha Moole, MD, co-founder of FindMyDirectDoctor. His research publications are listed on Google Scholar at https://scholar.google.com/citations?user=qAtsWqkAAAAJ.

## Record-level data

This dataset has counts only. Record-level research data, including history over time, is available from FindMyDirectDoctor under a separate license. To ask about it, please use the contact page at https://www.findmydirectdoctor.com/contact-us.

## License and credit

The data is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0). You may copy, share and build on the data, even for business use, as long as you give credit and say if you made changes.

Credit line: FindMyDirectDoctor Direct Care Database, Find My Direct Doctor LLC, https://www.findmydirectdoctor.com/direct-care-statistics

License deed: https://creativecommons.org/licenses/by/4.0/
Legal code: https://creativecommons.org/licenses/by/4.0/legalcode

## How to describe and cite the numbers

Please describe each number as the clinicians tracked by FindMyDirectDoctor as of the date, or as the number of clinicians in the FindMyDirectDoctor Direct Care Database. Please do not describe them as a count of every direct care clinician in the United States.

The citation format from the cite page is:

Find My Direct Doctor LLC. "Page title." FindMyDirectDoctor, data as of Month D, YYYY. Web address.

For this dataset, using the data downloads page:

Find My Direct Doctor LLC. "Download the Direct Care Statistics Data." FindMyDirectDoctor, data as of November 29, 2026. https://www.findmydirectdoctor.com/direct-care-statistics/data.

A machine-readable citation is in CITATION.cff.

## Report an error

To report an error in this dataset, please use the contact page of the FindMyDirectDoctor website. The How to cite page, https://www.findmydirectdoctor.com/direct-care-statistics/cite, has a link to it. To report a clinician profile that is out of date, please use the report a correction link on the methodology page, https://www.findmydirectdoctor.com/direct-care-statistics/methodology.

## Version history

Each line is a published snapshot, from the changelog page at https://www.findmydirectdoctor.com/direct-care-statistics/changelog. The number is the clinicians tracked on that date. This package holds the snapshot for 2026-11-29 only.

| Data as of | Clinicians tracked | Status on the changelog |
|---|---|---|
| 2026-11-29 | 18,475 | Current snapshot, and the one in this package |
| 2026-11-28 | 18,525 | Replaced by a newer one |
| 2026-11-27 | 18,556 | Replaced by a newer one |
| 2026-11-26 | 18,606 | Replaced by a newer one |
| 2026-11-25 | 18,668 | Replaced by a newer one |
| 2026-11-24 | 18,708 | Replaced by a newer one |
| 2026-11-23 | 18,627 | Replaced by a newer one |
| 2026-11-22 | 18,171 | Replaced by a newer one |
| 2026-11-21 | 17,986 | Replaced by a newer one |
| 2026-11-20 | 17,859 | Replaced by a newer one |
| 2026-11-19 | 17,747 | Replaced by a newer one |
| 2026-11-18 | 16,622 | Replaced by a newer one |
| 2026-11-16 | 16,429 | Replaced by a newer one |
| 2026-11-15 | 16,424 | Replaced by a newer one |

A change from one date to the next shows a change in what our database tracks. It does not show how the number of direct care clinicians in the United States changed, so please do not read this table as growth or as a trend.

This dataset is general information, not medical, financial or tax advice.
