# Cardiovascular risk factors and venous thromboembolism

**Matched case-control study | Kenyatta National Hospital, Kenya**

This repository presents the conditional logistic regression analysis of hypertension, diabetes mellitus and lipoprotein(a) in relation to venous thromboembolism (VTE). It contains analysis code and aggregate estimates only.

| Study role | Contributor |
| --- | --- |
| Principal Investigator | Dr. Salma A. Elmi |
| Data Manager and Statistician | Chrispin O. Oyieng |

## Analysis

- Identify eligible, consented participants with completed study forms and retain matched sets with one case and one control.
- Use the case's VTE diagnosis as the index date for both members of each pair.
- Fit conditional logistic regression models stratified by matched pair. Retain smoking history, recent surgery, oral contraceptive exposure and prior VTE as a priori covariates. Screen the other candidate covariates at crude p < 0.20.
- Compare the primary definitions with diagnoses regardless of timing and a higher lipoprotein(a) threshold. Each model includes only pairs complete for its own variables.

## Results

Matched odds ratios with 95% confidence intervals. The first three rows are primary analyses; the others assess sensitivity to exposure definitions.

| Exposure | Crude | Adjusted |
| --- | ---: | ---: |
| Hypertension, at least six months before index | 2.000 (0.751-5.329) | 0.608 (0.130-2.853) |
| Diabetes, at least six months before index | 1.500 (0.251-8.977) | 0.489 (0.032-7.487) |
| Lipoprotein(a) above 30 mg/dL | 0.933 (0.451-1.934) | 0.708 (0.236-2.128) |
| Hypertension, any timing | 1.750 (0.734-4.172) | 0.881 (0.247-3.145) |
| Diabetes, any timing | 1.000 (0.290-3.454) | 0.635 (0.057-7.062) |
| Lipoprotein(a) above 40 mg/dL | 0.750 (0.355-1.585) | 0.677 (0.232-1.976) |

All adjusted intervals include 1. The estimates are imprecise and do not establish either a protective effect or the absence of an association.

## Repository guide

- [R Markdown analysis](analysis/VTE_Analysis.Rmd)
- [Standalone HTML report](analysis/VTE_Analysis.html) (download and open locally)
- [Aggregate model estimates](results/matched-estimates.csv)
- [Variable definitions and coding](documentation/data_dictionary.md)

## Reproducing the analysis

The confidential SPSS file is not distributed. Authorized researchers can run the following in R from the repository root with Pandoc installed. Set the environment variable `VTE_SAV` to the private file's absolute path outside the repository before starting R.

```r
install.packages(c("rmarkdown", "knitr", "dplyr", "stringr", "survival",
                   "haven", "tidyr", "purrr", "forcats", "broom"))
rmarkdown::render("analysis/VTE_Analysis.Rmd")
```

The public workflow is limited to the six matched exposure models. Individual records, source forms, record-level audits, free-text responses and original clinical reports are excluded.
