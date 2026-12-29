# Data Dictionary

**Project:** Childcare Access Across Sofia's Administrative Districts  
**Version:** 0.2 (working draft)  
**Prepared:** 29 December 2026

This document describes the variables available for the district-level analysis of reported unaccepted children, historical population change, building permits and childcare capacity. It records definitions, units, reference periods, calculation rules and known limitations before formal statistical testing.

The initial data exploration and integration have already taken place. This dictionary is a working specification, not a preregistration made before observing the data.

## 1. Dataset overview and provenance

The unit of observation is one of the 24 administrative districts of Sofia Municipality. The datasets are joined on `district` to create the analytical table `data_combined`. The previous integration produced 24 matched districts. This should be reproduced and checked in the final notebook.

| ID | Dataset and provider | Reference period | Original format | Preparation |
|---|---|---|---|---|
| S1 | National Statistical Institute (NSI), census report | 1 Feb 2011; 7 Sep 2021 | PDF | Manual transcription to CSV; arithmetic and aggregate checks |
| S2 | Sofia Municipality, Ima Myasto (Има място) | Admission snapshot: 28 Nov 2026, subject to local file verification; other fields may have earlier reference dates | JSON | Normalization of nested district records |
| S3 | Sofia Municipality, Architecture and Urban Planning (NAG), administrative permits report | Calendar years 2023 and 2024 | PDF | Manual transcription of the district table and central NAG chart; reconciliation of annual totals |

The Ima Myasto JSON files were downloaded on 19 December 2026. Preserve the original local files and document their reference dates separately from the download date. S2 and S3 arise from different municipal administrative processes; S1 is an independent national statistical source.

### Definition status

- **Documented:** supported by an identified public source or a stated project calculation.
- **Verify locally:** the public indicator is documented, but its correspondence to the exact field in the downloaded JSON, its date, or its coverage needs confirmation.
- **Provisional:** the field name is available, but its precise meaning or calculation has not been established. Do not rely on it for formal inference yet.

## 2. Identifier and population variables

Source: S1, Table 1, population change by district, 2011–2021. Dates are census reference dates, not annual averages.

| Variable | Data type / unit | Definition | Reference period | Role / status |
|---|---|---|---|---|
| `district` | String | Administrative district name in Bulgarian; common join key | Study geography | Identifier; documented; verify unique and consistent names |
| `population_2011` | Integer, persons | Total census population | 2011-02-01 | Baseline; documented |
| `population_2021` | Integer, persons | Total census population | 2021-09-07 | District size and normalization denominator; documented |
| `population_change` | Integer, persons | Population in 2021 minus population in 2011 | 2011–2021 | Candidate explanatory variable; documented |
| `population_change_pct` | Numeric, % | Population change relative to population in 2011 | 2011–2021 | Candidate primary demographic indicator; documented |

Population change is not the same as natural increase: it incorporates the net effect of demographic processes between the two censuses. These counts cover all ages. The 2021 population is a historical denominator, not an estimate of current residents or children eligible for admission.

## 3. Childcare variables

Source: S2. The public platform describes its reported unaccepted-children measure as a comparison of waiting children and available places within the same district and birth cohort. Its admission snapshot on 28 November 2026 reports 7,705 unaccepted children (5,411 nursery and 2,294 kindergarten). These published totals are benchmarks to compare against the original local file, not observations newly computed for this project.

### Main and supporting indicators

| Variable | Data type / unit | Definition or working interpretation | Reference period | Role / status |
|---|---|---|---|---|
| `unaccepted_children` | Integer, children | Reported number of unaccepted children; proxy for unmet childcare demand, after the platform's matching procedure if the field is confirmed | Likely 2026-11-28 | Proposed primary outcome; verify locally |
| `unaccepted_kindergarten` | Integer, children | Reported unaccepted children in kindergarten cohorts | Likely 2026-11-28 | Supporting outcome; verify locally |
| `unaccepted_nursery` | Integer, children | Reported unaccepted children in nursery cohorts | Likely 2026-11-28 | Supporting outcome; verify locally |
| `capacity_total` | Integer, places | Reported administrative capacity of childcare facilities | Earlier consolidated report; exact date to verify | Candidate explanatory variable; verify locally |
| `enrolled_total` | Integer, children | Reported enrolled children | Earlier consolidated report; exact date to verify | Supporting indicator; verify locally |
| `institution_count` | Integer, facilities | Number of facilities included in the district aggregate; confirm whether branches count separately | Verify | Context; provisional |
| `free_places` | Integer, places | Availability field; cannot yet equate it with publicly announced vacancies or places remaining after matching | Verify | Context; provisional |
| `announced_places` | Integer, places | Candidate field for announced vacancies; verify the admissions categories and reporting basis | Check `announced_places_date` | Context; provisional |
| `announced_places_date` | Date | Reported date of the announced-places field | Check local values | Metadata; verify locally |
| `remaining_places` | Integer, places | Candidate field for places remaining after the matching procedure | Verify | Context; provisional |
| `waiting_children` | Integer, children | Waiting-children field; exact treatment of preferences and transfers needs field-level verification | Verify | Diagnostic; provisional |
| `shortage` | Integer, apparent count | Source field labelled shortage; exact relationship to `unaccepted_children` is not established | Verify | Diagnostic; provisional |

### Other available JSON fields

The following fields were observed in the normalized district schema but are not part of the planned core analysis:

| Fields | Working interpretation / reason for exclusion |
|---|---|
| `kindergarten_shortage`, `nursery_shortage` | Alternative shortage fields; establish definitions before use |
| `waiting_kindergarten`, `waiting_nursery`, `adjusted_waiting`, `waiting_incomplete` | Waiting-count components and a boolean completeness flag; aggregation rules need verification |
| `cohorts` | Nested birth-cohort records; not a scalar district-level variable |
| `project_count`, `project_places` | Project-related counts; planned places do not establish operating capacity |
| `compensation_children`, `compensation_cents` | Compensation indicators; exact field units, period and coverage to verify; outside the research scope |
| `latitude`, `longitude` | Geographic coordinates; not explanatory variables in the planned analysis; reference point and CRS to verify if mapping |

### Important interpretation limits

- The publicly reported unaccepted-children indicator is distinct from the raw waiting count. Announced places and remaining places may also be different concepts.
- Confirm whether children are grouped by residence, first-choice district, or facility location, and whether the count is unique across districts. Do not assume either without a definition.
- A child waiting for a suitable place and a free place in another age group or district need not offset one another.
- Capacity and enrollment are administrative counts from an earlier report, while vacancies can be updated separately. Do not assume all fields refer to the same date.
- The provider documents missing capacity values represented by negative sentinel values in underlying records, with zeros used in the aggregate. A locally non-null district total therefore does not guarantee complete underlying information.
- Reported unaccepted children do not represent every family that needs childcare, the admission refusal rate, or an exact count of missing physical places.

## 4. Building permit variables

Source: S3, report slide 7. The table separates permits issued by district administrations from those issued centrally by NAG; the accompanying chart distributes the central NAG permits by district. The project's combined permit counts include both components.

| Variable | Data type / unit | Definition | Reference period | Role / status |
|---|---|---|---|---|
| `permits_2023`, `permits_2024` | Integer, permits | Permits issued by district administrations | 2023, 2024 | Source components; documented |
| `nag_permits_2023`, `nag_permits_2024` | Integer, permits | Centrally issued NAG permits allocated to each district | 2023, 2024 | Source components; documented; verify chart transcription |
| `floor_area_2023`, `floor_area_2024` | Numeric, m² | Gross floor area reported for the corresponding district-issued permits in the table | 2023, 2024 | Context only; does not include the district allocation of central NAG floor area |
| `permits_change`, `permits_change_pct` | Integer / numeric, permits / % | Change in district-issued permits only, absolute and relative to 2023 | 2023–2024 | Intermediate calculations; not the combined measure |
| `total_permits_2023`, `total_permits_2024` | Integer, permits | District-issued permits plus centrally issued NAG permits in each year | 2023, 2024 | Combined annual explanatory indicators; documented calculation |
| `total_permits_change` | Integer, permits | Combined permits in 2024 minus combined permits in 2023 | 2023–2024 | Supporting indicator; documented calculation |
| `total_permits_change_pct` | Numeric, % | Combined permit change relative to 2023 | 2023–2024 | Supporting indicator; documented calculation |
| `permits_2023_2024` | Integer, permits | Sum of combined permits from both years | 2023–2024 | Candidate primary construction indicator; documented calculation |

Published annual totals are 2,773 permits in 2023 and 2,074 in 2024, including 323 and 217 central NAG permits respectively. The two-year combined total is 4,847. Reconcile both the annual totals and the district-level transcription, not only the two-year total.

Permits describe authorization activity, not completed buildings, new dwellings, new families or exclusively residential construction. Floor area is not a count of dwellings.

## 5. Derived analytical variables

These are project-defined calculations. The name of each rate is retained from the existing notebook. The rates refer to 2021 residents, even when the numerator comes from a later period.

| Variable | Definition / formula | Unit | Role and limitation |
|---|---|---|---|
| `unaccepted_per_1000_residents` | 1,000 × unaccepted_children / population_2021 | Reported unaccepted children per 1,000 residents | Relative outcome; not a refusal rate or a rate per eligible children |
| `permits_per_1000_residents` | 1,000 × permits_2023_2024 / population_2021 | Two-year permits per 1,000 residents | Relative construction activity; not an annual rate |
| `capacity_per_1000_residents` | 1,000 × capacity_total / population_2021 | Administrative places per 1,000 residents | Relative capacity; denominator includes all ages |
| `occupancy_rate` | 100 × enrolled_total / capacity_total (verify existing notebook calculation) | % | Diagnostic only until coverage and dates are reconciled; values above 100% should be investigated, not automatically capped or treated as errors |

Other project-derived changes:

- `population_change = population_2021 - population_2011`
- `population_change_pct = 100 * population_change / population_2011`
- `total_permits_2023 = permits_2023 + nag_permits_2023`
- `total_permits_2024 = permits_2024 + nag_permits_2024`
- `total_permits_change = total_permits_2024 - total_permits_2023`
- `total_permits_change_pct = 100 * total_permits_change / total_permits_2023`
- `permits_2023_2024 = total_permits_2023 + total_permits_2024`

Check denominators for zero or missing values before dividing. Preserve numeric precision internally; round only for presentation or when reproducing a published rounded indicator.

Absolute counts reflect the magnitude of the reported burden, while rates permit a size-relative comparison. Correlations between ratios sharing the same population denominator can be misleading. Compare absolute and relative measures, and examine district size explicitly rather than interpreting either version in isolation.

## 6. Proposed variable selection

| Concept | Proposed core measure | Complementary or diagnostic measure |
|---|---|---|
| Reported unmet childcare demand | `unaccepted_children` (conditional on source verification) | `unaccepted_per_1000_residents`; split by nursery and kindergarten for descriptive context |
| Historical population change | `population_change_pct` | `population_change` and district size |
| Building permit activity | `permits_2023_2024` | `permits_per_1000_residents` |
| Administrative childcare capacity | `capacity_total` | `capacity_per_1000_residents` |

This is a proposed selection, not a finalized hypothesis testing plan. The four core measures should not be selected or substituted on the basis of which one yields a smaller p-value.

## 7. Validation checklist before hypothesis testing

- [ ] Confirm dates, files and exact indicator definitions using the archived local snapshot and provider documentation.
- [ ] Confirm what district assignment and unique-child counting mean for unaccepted children.
- [ ] Confirm that `district` is non-null and unique in each district dataset; compare the sets before merging.
- [ ] Confirm one-to-one integration of all 24 districts.
- [ ] Recompute population change and check the published census totals: 1,291,591 in 2011 and 1,274,290 in 2021.
- [ ] Reconcile the two permit components and annual totals separately.
- [x] Compare the local `unaccepted_children` total and the nursery/kindergarten breakdown to the November 2026 source benchmark. The notebook results match the published totals: 7,705 overall, 2,294 kindergarten and 5,411 nursery.
- [x] Verify that `unaccepted_children = unaccepted_kindergarten + unaccepted_nursery` for all 24 districts. The row-by-row comparison followed by `.all()` returned `True`.
- [ ] Compare `free_places`, `announced_places` and `remaining_places`; inspect `announced_places_date`.
- [ ] Establish the exact capacity and enrollment reference period and coverage; investigate occupancy values above 100%.
- [ ] Check missingness, negative counts, underlying source sentinels, duplicate identifiers and valid denominators.
- [ ] Confirm the formulas for derived measures and document any changes.
- [ ] Document exclusions, source attribution and redistribution terms before publishing data.

## 8. Sources and documentation

All links consulted for this draft on 29 December 2026. The project uses the previously downloaded source files, not a newly downloaded dataset.

- S1 — National Statistical Institute, *Population in Sofia (capital) as of 7 September 2021*, population change by district, Table 1, [territorial statistical office report, PDF p. 6](https://www.nsi.bg/tsb/wp-content/uploads/2023/01/Census2021-Sofia_TI2.pdf#page=6); [NSI alternative publication, PDF p. 5](https://www.nsi.bg/sites/default/files/files/pressreleases/Census2021_Population_SOF.pdf#page=5).
- S2 — Sofia Municipality, [Ima Myasto public dashboard](https://imamiasto.com/), [district JSON endpoint](https://imamiasto.com/api/v1/districts), [API data-quality documentation](https://imamiasto.com/api/v1/data-quality), [site map and open-data license](https://imamiasto.com/karta-na-saita). The platform identifies its open data as CC BY 4.0; retain attribution and distinguish the project's calculations from source statistics. The district endpoint was identified in the data catalogue but the downloaded JSON itself was not inspected when preparing this draft.
- S3 — Sofia Municipality, *Planned (Over)Development of Sofia* (January 2025 presentation), [building permits for 2023 and 2024, PDF slide 7](https://www.sofia.bg/documents/d/guest/2025-01-28-planiranoto-pre-zastroavane-na-sofia__-prezentacia-_012025#page=7). Underlying source: the municipal administrative acts information system (EISAASO). Reported counts were transcribed from the table and chart. Verify reuse terms for source-file redistribution before publication.

This dictionary is a draft based on public documentation and the column names and results previously shared from the notebook. The original local source files and complete notebook have not been independently inspected. Resolve provisional definitions and update the status before committing a final version of the research plan.
