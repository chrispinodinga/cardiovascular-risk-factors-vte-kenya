# Cardiovascular risk factors and venous thromboembolism

**Matched case-control study | Kenyatta National Hospital, Kenya**

This matched case-control study examined the associations of hypertension, diabetes mellitus and lipoprotein(a) with venous thromboembolism (VTE).

| Study role | Contributor |
| --- | --- |
| Principal Investigator | Dr. Salma A. Elmi |
| Data Manager and Statistician | Chrispin O. Oyieng |

## Statistical methods

Each matched pair consisted of one case and one control. The case’s VTE diagnosis date served as the index date for both participants.

Conditional logistic regression models were stratified by matched pair and adjusted for smoking history, recent surgery, oral contraceptive exposure and prior VTE. Additional covariates were selected using a crude p-value threshold of 0.20. Each model included pairs with complete data for the variables in that model.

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

## Analysis files

- [R Markdown analysis](analysis/VTE_Analysis.Rmd)
- [Analysis report](analysis/VTE_Analysis.html)
- [Aggregate model estimates](results/matched-estimates.csv)
- [Variable definitions and coding](documentation/data_dictionary.md)

## Data availability

Patient-level data are not publicly available to protect participant confidentiality.
