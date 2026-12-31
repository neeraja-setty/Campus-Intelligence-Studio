# Campus Intelligence Studio
**College-agnostic institutional research and decision-support prototype**

**Portfolio lead:** Neeraja Sanagapalli | **Version:** 3.2 | **First private build:** December 30, 2026 (Pacific)

My experience supporting student inquiries and scheduling in Student Services at Avila University led me to think about how student support information could be easier to use. I later explored Merced College’s public reporting and developed this independent concept to make institutional data easier to understand without losing analytical rigor. The project was inspired by publicly documented institutional-effectiveness workflows at Merced College, including its public Student Population dashboard listing. I set the problem, selected the portfolio direction, and guided iterative product decisions, including the metric governance requirements and verification checks. I used AI-assisted coding for implementation and test scaffolding. This is an independent portfolio project, not commissioned by or affiliated with any college.

**Live interactive demo:** [Launch Campus Intelligence Studio](https://campus-intelligence-studio-demo.ablazeleaf.chatgpt.site) — public, no sign-in required. Explore the five student equity outcomes, SQL, planning, and referral workflows using 315 fictional aggregate records. The real-data prototype remains private; the Merced and peer-college findings and 8,252-record verification results below refer to that original case study.

![Overview: public Central Valley peer benchmarking](01-overview.jpg)

## What it does

- Compares all five official Student Equity Plan outcomes across four Central Valley colleges: enrollment, persistence, first-year transfer-level math and English, three-year completion, and eligible-exiter transfer.
- Applies college, academic year, equity group and metric filters to charts, the spreadsheet-style data preview and filtered SQL view.
- Shows actual Merced population metrics and accreditation standards separately from DataVista outcome cohorts.
- Screens for disproportionate impact with CCCCO's PPG-1 methodology, comparing eligible subgroups against all other students.
- Supports public or synthetic CSV/Excel files in browser memory, local SQLite queries, reversible exact-duplicate cleanup, and CSV/SQL exports.
- Includes fictional program-review and student-support sandboxes; supports bundled public, user-uploaded, and fictional demo modes.

## Selected findings (public data)

| Merced College | 2022–23 | 2023–24 | 2024–25 |
|---|---:|---:|---:|
| Annual unduplicated headcount | 16,371 | 18,175 | 20,118 |
| Degree-applicable credit headcount | 14,866 | 17,312 | 19,246 |
| Fully online course participants | 12,486 | 13,613 | 15,172 |
| Course success | 71% | 72% | 73% |
| Institution-set standard | 68% | 68% | 69% |
| Stretch goal | 74% | 74% | 75% |

Headcount increased 10.7% in 2024–25 compared with the preceding year and 22.9% over two years. Course success was four percentage points above the minimum standard and two points short of the stretch goal. These are separate measures; online participation is not an exclusive modality breakdown. The figures do not establish causality.

![Population and planning: published accreditation metrics](03-population-planning.jpg)

### Latest available longer-term outcomes (Merced)

| Outcome | Cohort year | Numerator / denominator | Rate |
|---|---|---:|---:|
| Three-year degree/certificate completion | 2021–22 | 543 / 2,804 | 19.4% |
| Transfer to a four-year institution (SEP eligible exiters) | 2020–21 | 311 / 915 | 34.0% |

These use separate eligible cohorts and reporting windows; they are not stages of a single student funnel. The newer cohort years are unavailable for these outcomes, not zero.

![Transfer comparison, 2020–21 cohort](04-transfer.jpg)

## Data sources and provenance

| Source | Snapshot or verification date | Scope |
|---|---|---|
| [CCC DataVista SEA bulk export](https://datavista.cccco.edu/exports/new) | Downloaded Dec 21, 2026 Pacific | 2,466 aggregate records, 13 fields, 2022–23 to 2024–25 |
| [DataVista SEP historical exports](https://datavista.cccco.edu/data_views/sep_report) | Downloaded Dec 30, 2026 Pacific | 5,786 additional aggregate records, 2018–19 to 2021–22; see source manifest |
| [Merced College 2026 ACCJC Annual Report](https://www.mccd.edu/wp-content/uploads/2026/05/2026-Annual-Report-Survey_submitted.pdf) | Verified Dec 30, 2026; hosted May 2026 (exact filing day not stated) | Annual headcount, credit and online participation, course standards |
| [Merced 2023–24 Student Success Annual Report](https://www.mccd.edu/wp-content/uploads/2025/03/Merced-College-Annual-Student-Success-Report-2023-24.pdf) | Verified Dec 30, 2026 | Published demographic shares |
| [Merced 2024 Annual Institutional Update](https://www.mccd.edu/wp-content/uploads/2025/03/2024MCAnnualUpdate.pdf) | Verified Dec 30, 2026 | Campus FTES, not unique student counts |
| [CCCCO PPG-1 methodology, 2022](https://www.cccco.edu/wp-content/uploads/2023/03/cccco-percentage-point-gap-minus-one-ppg-1-methodology-notes-2022-accessible-20220414-a11y.pdf) | Verified Dec 30, 2026 | Equity comparison and statistical threshold |
| [Merced Institutional Effectiveness dashboards](https://www.mccd.edu/about-merced-college/divisions/instruction/institutional-effectiveness/data-dashboards/) | Verified Dec 30, 2026 | Public reporting context: Tableau and Student Population listed as coming soon |
| [Merced 2025–28 Student Equity Plan](https://www.mccd.edu/wp-content/uploads/2025/11/Merced-College-Student-Equity-Plan-ES-2025-2028_FINAL.pdf) | Verified Dec 30, 2026 | Published priority populations and equity strategies |

The combined 8,252-row DataVista dataset includes Merced (2,068), Fresno City (2,212), Modesto Junior (2,171) and Reedley (1,801) records. The original 2,466 recent records are unchanged; 5,786 non-overlapping historical records were appended. One row is a reported aggregate observation, not a student. The private prototype preserves the original public data. User-provided figures are not described as independently verified.

## Metric governance and calculations

| Metric ID | Meaning | Calculation |
|---|---|---|
| 300 | First-time applicant same-college enrollment | Eligible first-time applicants who enrolled / eligible first-time applicants |
| 453 | Next-primary-term persistence, any college | Eligible cohort students persisting / eligible cohort |
| 501 | First-year completion of both transfer-level math and English within district | Successful eligible students / eligible cohort |
| 619 | Three-year completion (SEP 619C) | Eligible cohort students completing an award within three years / eligible cohort |
| 620 | Transfer (SEP 620C) | Eligible exiters transferring to a four-year institution in the following year / eligible exiters |

[Official SEP definitions](https://www.cccco.edu/wp-content/uploads/2025/02/2025-28-student-equity-plan-faqs-a11y.pdf#page=7). Transfer eligibility includes 12+ units earned at any CCC and exit from the system at the end of the three-year cohort. Historical applicant-denominator anomalies should be interpreted alongside the [DataVista corrections memo](https://datavista.cccco.edu/resources/183).

Each rate uses its matching numerator and denominator from a single unambiguous reported observation. Compare same year, metric and subgroup. Do not sum overlapping categories or average their percentages. Missing outcomes are unavailable, not zero.

**PPG-1:** for subgroup successes g, denominator n, overall successes t, and overall denominator N:
- Subgroup rate p = g/n.
- All-other rate = (t − g)/(N − n).
- Gap (percentage points) = 100 × [p − (t − g)/(N − n)].
- Threshold (percentage points) = 100 × max(0.02, 1.96 × sqrt(p × (1 − p)/n)).
- Adverse disparity is flagged when the gap is at or below the negative threshold, for positive outcomes.
- Additional successes needed at fixed cohort size = round up max(0, all-other rate − p) × n. Withhold results for pooled/unknown/masked groups, cohorts of 10 or fewer, missing or ambiguous rows and inconsistent totals.

Example: Merced 2023–24 persistence, ethnicity lens. The eligible White subgroup is 295/554 = 53.2%; all others = (2,296 − 295)/(3,454 − 554) = 69.0%. Gap −15.8 pp; threshold 4.2 pp; estimated 88 additional successes for equal rates. This is an independent screening calculation, not an official institutional finding or a causal claim. The college's own equity plan uses specified cohorts and baseline years. Review eligibility, cohort composition, transfer patterns and dual enrollment before interpreting differences; these are possible factors to investigate, not established explanations. Pooled masked and unknown categories are excluded from cross-college and year comparisons.

![Equity comparison and independent PPG-1 screening](02-equity.jpg)

## Verification results

**December 30, 2026 Pacific.** The dashboard, year filters, PPG-1 output, SQL engine, mode isolation, scenario values and fictional referrals were checked in a browser. The real Fresno public CSV was tested through the implemented import handler and SQLite WASM using a DOM test harness.

| Test | Expected | Observed |
|---|---|---|
| Fresno file rows / columns | 665 / 13 | 665 / 13 |
| College options after import | Fresno City College only | Fresno City College only |
| 2023–24 enrollment | 3,574 / 15,250 | 23.4% |
| 2023–24 persistence | 3,655 / 5,406 | 67.6% |
| 2023–24 math and English | 679 / 5,406 | 12.6% |
| Small cohorts masked in SQL | 2 | 2 |
| Missing Fresno population | N/A, not Merced figures | N/A |
| Public demo SQL count | 8,252 | 8,252 |
| Merced completion, 2021–22 | 543 / 2,804 | 19.4% |
| Merced transfer, 2020–21 | 311 / 915 | 34.0% |
| Merced transfer, 2024–25 | N/A | N/A |
| Merced 2024–25 persistence | N/A | N/A |

Desktop screenshots show meaningful selections, including the two new longer-term outcomes. The native browser file-picker remains a separate unverified check; the import handler was tested with the real CSV bytes. See the [verification summary](VERIFICATION.md).

## Architecture and reproducibility

The prototype uses HTML, CSS, JavaScript, SQLite via sql.js WebAssembly and SheetJS for browser-local spreadsheet parsing. Public DataVista data is processed in memory; no server-side data upload is required. Refreshing resets session changes.

Reproduce the source selection using the linked DataVista Student Equity Plan reports: select Merced, Fresno City, Modesto Junior and Reedley; use the same cohort year, metric and subgroup for each comparison. Reference [the public methodology](https://datavista.cccco.edu/data_views/sep_report). The public repository does not redistribute the underlying data extracts or application code. A private working demo and fuller technical evidence are available for review on request.

## Limitations

- Independent prototype: no live SIS, Tableau or Power BI integration; no affiliation, production permission scheme, or official PPG-1 determination.
- Unavailable campus headcounts, exclusive modalities and duplicated enrollment are not invented.
- Known college-schema denominators of 10 or fewer are masked in the working data and SQL. No complementary suppression or guaranteed de-identification; generic datasets cannot automatically identify confidential information.
- Use public and fictional data only. No production storage or processing of confidential student records.
- Full accessibility audit, physical phone and native file-picker checks, and formal institutional privacy/security review remain deployment considerations.

**Live demonstration:** A guided walkthrough of the working prototype, analytical methodology, and validation results is available upon request.

