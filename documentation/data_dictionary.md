# Analysis variables

Selected variables used in the matched case-control analysis.

| Field | Interpretation |
| --- | --- |
| elig_decision, consent_obtained | Eligibility and consent; both must equal 1. |
| proforma_complete | Completed form coded 2. |
| match_id | Matched pair identifier used for stratification. |
| study_group | 1 = VTE case, 2 = matched control. |
| vte_dx_date | Case diagnosis date used as the shared index date. |
| htn_dx, dm_dx | Recorded hypertension and diabetes history. |
| htn_dx_date, dm_dx_date | Diagnosis dates used to establish timing relative to index. |
| lpa_nmolsl, lpa_mgdl | Lipoprotein(a) source fields. The study treated an entry in the alternate field as a misplaced molar value and divided by 2.5 to approximate mg/dL. This is a study-specific assumption, not a universal conversion. |
| smoke_hist, surg_hist | Smoking and surgery history. Recent surgery uses a three-month window. |
| ocp_current, ocp_months | Oral contraceptive use and duration used to derive exposure within six months of index. |
| vte_diag_prior | Prior VTE. |
| fh_vte, fh_ascvd | Family history of VTE and atherosclerotic cardiovascular disease. |

Missing values were not treated as negative responses.
