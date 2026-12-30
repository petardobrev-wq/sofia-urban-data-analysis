# Research Plan



## Problem Formulation

Access to nurseries and kindergartens remains an important issue for many families in Sofia. According to the [Ima Myasto platform](https://imamiasto.com/), 7,705 children were reported as unaccepted as of November 28, 2026.

However, the number of unaccepted children varies widely across the city's administrative districts. This project explores how these differences are related to historical population change, building permit activity, and childcare capacity. By combining data from three sources, the study aims to provide a better understanding of how urban development and childcare provision are connected across Sofia.

## Background and Related Work

Childcare accessibility in Sofia has already been examined from several perspectives. [Karamitov et al. (2023)](https://doi.org/10.1109/BigData59044.2023.10386625) used spatial analysis to study the distribution and accessibility of kindergartens, while [Sofiaplan](https://www.sofia.bg/bg/web/guest/deficit-and-reserve-of-land) assessed childcare land requirements based on the number of children and land-area standards.

Sofia Municipality's [First Seven strategy](https://www.sofia.bg/bg/web/guest/w/7043449) reported that nearly 70% of unaccepted children in autumn 2025 were concentrated in seven districts. A [May 2026 update](https://imamiasto.com/novini/2026-05-22-nedostigat-na-mesta-v-detskite-gradini-i-yasli) also highlighted staffing shortages, suggesting that childcare access depends on more than infrastructure alone.

Rather than focusing on walking accessibility or land requirements, this project examines statistical relationships between demographic change, building permit activity, administrative childcare capacity and reported unaccepted children across Sofia's 24 districts. The analysis aims to complement existing work without making causal claims.

## Research Objectives

The main objective of this project is to examine how demographic change, building permit activity and childcare capacity are associated with the reported number of unaccepted children across Sofia's administrative districts.

The specific objectives are to:

- Describe the distribution of unaccepted children across the 24 districts.
- Measure the strength and direction of the relationships between the selected variables.
- Compare absolute counts with indicators per 1,000 residents, using the 2021 census population as a reference.
- Assess how sensitive the observed relationships are to the choice of indicators and potentially influential observations.

## Research Questions

### Main Research Question

How are historical population change, building permit activity and reported childcare capacity associated with the reported number of unaccepted children across Sofia's administrative districts?

### Secondary Research Questions

1. What is the relationship between percentage population change from 2011 to 2021 and the reported number of unaccepted children in November 2026?
2. What is the relationship between the number of building permits issued during 2023–2024 and the reported number of unaccepted children?
3. How is reported administrative childcare capacity associated with the number of unaccepted children across the districts?

### Additional Research Question

How do the observed relationships change when absolute counts are compared with indicators per 1,000 residents, using the 2021 census population as a reference?

## Research Scope

The study covers all 24 administrative districts of Sofia Municipality, with each district representing one observation.

The analysis combines population data from the 2011 and 2021 censuses, building permits issued during 2023–2024, and childcare data, including the admission snapshot from November 28, 2026. Reported childcare capacity comes from an earlier administrative report, whose exact reference date could not be established.

The project follows a quantitative, observational approach, using district-level cross-sectional comparisons of indicators measured across different reference periods. Its focus is on comparing districts and examining statistical associations rather than changes in childcare demand over time.

The analysis acknowledges differences in reference periods, the use of total population rather than the childcare-age population, and the limitations of building permits as an indicator of urban development.

## Research Hypotheses

The study examines three primary relationships with the reported number of unaccepted children (`unaccepted_children`):

1. Historical population change (`population_change_pct`).
2. Building permit activity (`permits_2023_2024`).
3. Reported childcare capacity (`capacity_total`).

For each relationship, the null hypothesis states that the population Spearman rank correlation coefficient is zero, while the alternative hypothesis states that it is different from zero under an assumed statistical model.

## Methodology

The initial data exploration will be followed by final data validation, descriptive statistics and visualization.

Spearman's rank correlation will be the primary measure of association, with Pearson correlation used for comparison. Two-sided permutation tests will be considered under an exchangeability assumption, using a significance level of 0.05. Holm correction will be applied to valid p-values from the three primary tests.

Absolute counts will be compared with indicators per 1,000 residents. The analysis will also examine the influence of district size and the potential limitations of using a shared population denominator.

A leave-one-out sensitivity analysis will assess whether individual districts strongly influence the observed correlations.

Since the dataset covers all 24 administrative districts rather than a random sample, statistical tests will be interpreted conditionally on their assumptions. The conclusions will emphasize the strength, direction and robustness of observed associations rather than statistical significance alone.

## References

- Karamitov, K., Petrova-Antonova, D., Hristov, E., & Borukova, M. (2023). [Supply-Demand Analysis of Urban Amenities Based on Walking Accessibility](https://doi.org/10.1109/BigData59044.2023.10386625). IEEE International Conference on Big Data.
- Sofiaplan. [Childcare Facility Land Deficit and Reserve](https://www.sofia.bg/bg/web/guest/deficit-and-reserve-of-land).
- Sofia Municipality (2026). [First Seven Strategy](https://www.sofia.bg/bg/web/guest/w/7043449).
- Sofia Municipality (2026). [Childcare Shortage Update, May 22, 2026](https://imamiasto.com/novini/2026-05-22-nedostigat-na-mesta-v-detskite-gradini-i-yasli).
- Sofia Municipality. [Ima Myasto – Open Childcare Data](https://imamiasto.com/).

Additional dataset sources are documented in the [Data Dictionary](data_dictionary.md).