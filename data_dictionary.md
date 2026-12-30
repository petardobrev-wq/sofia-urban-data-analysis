# Data Dictionary

**Childcare Access Across Sofia's Administrative Districts**

This project brings together population, childcare and building permit data to explore how the reported number of unaccepted children varies across Sofia and how it relates to demographic change, construction activity and childcare capacity. The combined dataset, `data_combined`, contains one row for each of the 24 administrative districts. This document explains the main variables and how to interpret them.

## 1. Data Sources

| Source | Period | Format |
|---|---|---|
| [National Statistical Institute (NSI), Table 1, p. 6](https://www.nsi.bg/tsb/wp-content/uploads/2023/01/Census2021-Sofia_TI2.pdf#page=6) | Census dates: 1 Feb 2011 and 7 Sep 2021 | PDF → CSV |
| [Ima Myasto – Sofia Municipality](https://imamiasto.com/) | Admission snapshot: 28 Nov 2026; capacity data from an earlier report (exact reference date unconfirmed) | [JSON](https://imamiasto.com/api/v1/districts) |
| [Sofia Municipality / NAG, p. 7](https://www.sofia.bg/documents/d/guest/2025-01-28-planiranoto-pre-zastroavane-na-sofia__-prezentacia-_012025#page=7) | 2023–2024 | PDF → manually extracted table and chart |

The population and construction tables were transcribed from the published reports. The childcare JSON was downloaded on 19 December 2026 and transformed into a flat table. All three datasets were matched using the district name.

Ima Myasto publishes its open data under CC BY 4.0 ([source and license information](https://imamiasto.com/karta-na-saita)). The source links above were consulted on 29 December 2026.

## 2. Key Variables

| Variable | Meaning | Unit |
|---|---|---|
| `district` | Administrative district; common join key | Name |
| `population_2011`, `population_2021` | Population at the two censuses | People |
| `population_change` | Change in population from 2011 to 2021 | People |
| `population_change_pct` | Percentage change since 2011 | % |
| `unaccepted_children` | Reported unaccepted children in nurseries and kindergartens after matching with available places | Children |
| `unaccepted_kindergarten`, `unaccepted_nursery` | Breakdown of the reported total | Children |
| `capacity_total` | Reported administrative capacity of the childcare facilities included in the dataset | Places |
| `enrolled_total` | Reported enrolled children | Children |
| `total_permits_2023`, `total_permits_2024` | District-issued and central NAG permits combined, by year | Permits |
| `permits_2023_2024` | Total permits issued over the two years | Permits |

The main outcome is `unaccepted_children`. The main factors are `population_change_pct`, `permits_2023_2024` and `capacity_total`. These variables are used in the three primary association analyses planned in the research plan.

Other fields, such as waiting counts and available places, provide context but will only be included if their definitions are sufficiently clear.

## 3. Calculated Metrics

Larger districts naturally tend to have higher absolute counts. To compare districts of different sizes, the analysis also uses indicators per 1,000 residents.

| Variable | Calculation |
|---|---|
| `population_change` | population_2021 − population_2011 |
| `population_change_pct` | 100 × population_change / population_2011 |
| `total_permits_2023` | permits_2023 + nag_permits_2023 |
| `total_permits_2024` | permits_2024 + nag_permits_2024 |
| `permits_2023_2024` | total_permits_2023 + total_permits_2024 |
| `unaccepted_per_1000_residents` | 1,000 × unaccepted_children / population_2021 |
| `permits_per_1000_residents` | 1,000 × permits_2023_2024 / population_2021 |
| `capacity_per_1000_residents` | 1,000 × capacity_total / population_2021 |

The reference population is the 2021 census count, not the current population or the number of children eligible for admission. Both absolute and relative measures will be examined.

## 4. Data Quality and Limitations

### Checks completed during initial exploration

- The three datasets were joined with one-to-one matches for all 24 districts.
- The population totals match the census report: 1,291,591 in 2011 and 1,274,290 in 2021.
- The combined building permit counts match the reported annual totals: 2,773 in 2023 and 2,074 in 2024 (4,847 in total).
- The local childcare dataset matches the published November 2026 totals: 7,705 unaccepted children, including 2,294 in kindergarten cohorts and 5,411 in nursery cohorts.
- In every district, unaccepted kindergarten children plus unaccepted nursery children equals the reported total.
- The values of `shortage`, `adjusted_waiting` and `unaccepted_children` match in all 24 districts.
- No missing values were detected in the combined district-level table. Data types will be checked again before statistical analysis.

### What these data can and cannot tell us

- **Childcare demand:** The platform compares waiting children with available places within each district and birth cohort. Its reported unaccepted count is an indicator of unmet demand, not a count of final admission refusals, a refusal rate or an exact count of missing physical places. Unique-child counting and district assignment still need clarification.
- **Childcare capacity:** Capacity and enrollment refer to an earlier report; the exact reference date and institutional coverage are not confirmed. Vacancies are updated separately. The [provider's data-quality notes](https://imamiasto.com/api/v1/data-quality) also describe missing capacity values in the underlying records. Reported enrollment exceeds capacity in 23 of the 24 districts; this should not be interpreted as proof of physical overcrowding.
- **Population and construction:** The datasets cover different periods. Building permits indicate authorized construction, not necessarily completed residential buildings or new households. District-issued and central NAG permits were combined following the published report. The annual totals were verified, but record-level duplication could not be independently assessed.
- **Statistical interpretation:** A relationship between two per-resident indicators can partly reflect their shared denominator. Any observed associations should be interpreted alongside district size and should not be treated as evidence of causation.

The initial exploration preceded the formal hypotheses. Remaining checks and decisions will be documented in the notebook and research plan.
