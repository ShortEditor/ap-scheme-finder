# AP Scheme Finder

A guide that tells a family or a student in Andhra Pradesh which government schemes they may qualify for, why, and where to go - with the official source and the date it was checked printed on every result.

Live: https://shorteditor.github.io/ap-scheme-finder/

**This is a guide, not an official determination.** The office that runs each scheme decides, on the documents you produce.

## What it does

- Two flows: a **student** branch (scholarships, fee reimbursement, maintenance support) and a **household** branch (pension, ration card, farm income support, housing, health cover, pension for unorganised workers).
- 10 to 12 plain-language questions, plus a few extra for students.
- Each result shows: the scheme name, what matched and the exact wording from the official page, what to carry, where to apply, the source URL and the date checked.
- "Don't know" is a valid answer. If a threshold is not stated on the official page, or the page leaves something open, the scheme is shown as **check at the office** instead of guessing a number.
- If nothing matches, the page says so instead of forcing a result.

Nothing is sent anywhere. The page is static and runs in the browser.

`index.html` is a single self-contained file: the styles, the matching script and an embedded copy of `schemes.json` all sit inside it, so the page works on GitHub Pages with no build step. `schemes.json` is the same data kept as a plain file so the criteria can be audited without reading the HTML.

## Data

All scheme data lives in [`schemes.json`](schemes.json). Each scheme carries:

| Field | Meaning |
| --- | --- |
| `source_id` | key into the `sources` list, which holds the URL and the date checked |
| `rules` | the criteria used for matching, each with the `quote` from the official page |
| `ambiguous` | what the page leaves open, with the quote and a plain note - shown as "check at the office" |
| `benefit` | only filled when the official page states the amount |
| `documents`, `apply_at` | what to carry and where to go |

Anyone can audit a claim by opening the source URL and reading the quote against it.

## Schemes included (15)

**Student (8)**

1. AP Post-Matric Scholarship - RTF (full tuition fee reimbursement) - Jnanabhumi
2. AP Post-Matric Scholarship - MTF (maintenance, Rs.10,000 ITI / Rs.15,000 polytechnic / Rs.20,000 degree and above) - Jnanabhumi
3. One Time Registration (OTR) - the step ST students must finish before applying - Jnanabhumi
4. Ambedkar Overseas Vidya Nidhi - Jnanabhumi (see the warning below)
5. Pre-Matric Scholarship for SC students, classes IX and X - Ministry of Social Justice and Empowerment
6. Post-Matric Scholarship for SC students (PMS-SC) - Ministry of Social Justice and Empowerment
7. National Means-cum-Merit Scholarship (NMMS) - Department of School Education and Literacy
8. PM-USP Central Sector Scheme of Scholarship (CSSS) - Ministry of Education

**Household (7)**

9. NTR Bharosa social security pension - AP
10. PM-KISAN - Department of Agriculture and Farmers Welfare
11. Ayushman Bharat PM-JAY (delivered in AP through Aarogyasri) - National Health Authority
12. Mahatma Gandhi NREGA - Department of Rural Development
13. Pradhan Mantri Awaas Yojana - Gramin - Department of Rural Development
14. Atal Pension Yojana - PFRDA
15. AP ration card / PDS rice entitlement - AP Civil Supplies

## Firm criteria vs "check at the office"

**Stated plainly on an official page, used as a hard rule:**

- Jnanabhumi post-matric: family income of Rs.2.50 lakh or less; 75% aggregate attendance; ITI, polytechnic, degree and above in government, aided or affiliated private colleges; private and deemed universities, distance education and management/spot quota excluded.
- MTF rates: Rs.10,000 ITI, Rs.15,000 polytechnic, Rs.20,000 degree and above per year.
- NTR Bharosa: BPL family with a white ration card; old age pension at 60 and above; disabled pension at 40% disability with no age limit; Rs.4,000 a month for old age and Rs.6,000 for disabled, per G.O.Ms.No.43 dated 13.06.2024.
- PM-KISAN: landholding farmer family; Rs.6,000 a year in three instalments; government employees, pensioners above Rs.10,000 a month and income-tax payers excluded.
- PM-JAY: Rs.5 lakh a family a year, SECC 2011 deprivation criteria, no cap on family size or age.
- MGNREGA: 100 days of guaranteed wage work for a rural household.
- PMAY-G: Rs.1.20 lakh in the plains; households in 0-2 kutcha wall houses prioritised.
- Atal Pension Yojana: age 18 to 40, savings bank account, income-tax payers excluded since 1 October 2022.
- Pre-Matric SC: classes IX and X, SC, parental income up to Rs.2.50 lakh.
- PMS-SC: SC students, post-matriculation, parental income up to Rs.2,50,000.
- NMMS: parental income up to Rs.3,50,000; 55% in class VII (5% relaxation for SC/ST); government, aided and local body schools only; Rs.12,000 a year.
- CSSS: above the 80th percentile in class XII; family income up to Rs.4.5 lakh; Rs.12,000 a year at graduation, Rs.20,000 at post-graduation.
- PDS rice: 5 kg per unit a month on a white card, 35 kg a card on AAY, both free.

**Marked "check at the office" (the page does not settle it):**

- Jnanabhumi land-holding rule (10 acres wet / 25 acres dry / 25 acres together) and the family-asset exclusions (government employee, four-wheeler, income-tax payee) - we do not ask these.
- Where the mother's bank account is missing, for MTF.
- The exact OTR portal address: the notice is on the Jnanabhumi home page, and no separate stable link is quoted here.
- Ambedkar Overseas Vidya Nidhi: the Jnanabhumi page still shows the 2023-24 cycle with a last date of 30.12.2023. The scheme is on the official portal but this year's dates are not stated there.
- PM-KISAN land size: the official FAQ says up to 2 hectares, but the scheme was extended to all landholding families on 31 May 2019. Both are quoted.
- PM-JAY: whether a household is on the SECC 2011 list is not something an income answer can settle.
- NTR Bharosa: widow, single women, weaver, toddy tapper, fisherman, cobbler, transgender and dappu artist pensions each have conditions the app does not ask about.
- PMAY-G: selection comes from the SECC 2011 permanent wait list and the Aawaas+ survey, not from a fresh application alone.
- Atal Pension Yojana contribution amount: depends on age and the pension chosen; not invented here.
- Ration card: the AP department page lists card types and the price list but states no income limit for a new card.
- Pre-Matric SC amount and last date: the official page states the criteria but not the amount or the deadline.
- NMMS: selection is by a state test at class VIII and depends on class VII marks, which the app does not ask.
- CSSS: the 80th percentile is worked out per board and stream.
- MGNREGA wage rate: not stated on the page used.

## What could not be verified

- The AP Aarogyasri site (aarogyasri.ap.gov.in) did not load when this data was collected, so the AP-specific health-scheme rules are not quoted. PM-JAY is described from the National Health Authority page and the AP delivery route is marked as something to confirm.
- No official page was found that states an income limit for a new AP ration card, so no figure is given.
- The current-year dates and amounts for Ambedkar Overseas Vidya Nidhi are not on the official page used.
- Schemes were deliberately left out rather than guessed at: AP state schemes whose official pages could not be reached or that could not be confirmed as running (for example free-gas-cylinder and school-support schemes) are not in the list. A short accurate list beats a long guessed one.

## Sources

Every URL with its checked date is in `schemes.json` under `sources`, and listed on the page under "Sources and when they were checked". Official domains only: `jnanabhumi.ap.gov.in`, `sspensions.ap.gov.in`, `civilsupplies.ap.gov.in`, `pmkisan.gov.in`, `pmindia.gov.in`, `nha.gov.in`, `nrega.dord.gov.in`, `dord.gov.in`, `pfrda.org.in`, `socialjustice.gov.in`, `dsel-education.gov.in`, `scholarships.gov.in`, `nfsa.gov.in`.

Data checked 2026-12-16. If a scheme has changed since then, the official page is right and this repository is out of date.
