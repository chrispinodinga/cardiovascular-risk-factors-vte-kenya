# Analysis variables

Selected field definitions for the matched regression workflow. No individual values are included.

| Field | Interpretation |
| --- | --- |
| elig_decision, consent_obtained | Eligibility and consent; both must equal 1. |
| proforma_complete | Completed form coded 2. |
| match_id | Pairing key used for stratification; values are confidential. |
| study_group | 1 = VTE case, 2 = matched control. |
| vte_dx_date | Case diagnosis date used as the shared index date. |
| htn_dx, dm_dx | Recorded hypertension and diabetes history. |
| htn_dx_date, dm_dx_date | Diagnosis dates used to establish timing relative to index. |
| lpa_nmolsl, lpa_mgdl | Lipoprotein(a) source fields. The study treated an entry in the alternate field as a misplaced molar value and divided by 2.5 to approximate mg/dL. This is a study-specific assumption, not a universal conversion. |
| smoke_hist, surg_hist | Smoking and surgery history. Recent surgery uses a three-month window. |
| ocp_current, ocp_months | Oral contraceptive use and duration used to derive exposure within six months of index. |
| vte_diag_prior | Prior VTE. |
| fh_vte, fh_ascvd | Family history of VTE and atherosclerotic cardiovascular disease. |

The R Markdown file specifies the detailed derivations and factor coding. Reproduction requires the original SPSS value labels. Missing model inputs are not automatically interpreted as negative responses.
