# Medicare Prescriber Anomaly Detection

Unsupervised anomaly detection on Medicare Part D prescribing data, checked against real-world outcomes: were the prescribers our model ranked as unusual later excluded from Medicare by the HHS Office of Inspector General (OIG)?

**Live dashboard (Tableau Public):** https://public.tableau.com/app/profile/michelle.messer2966/viz/MedicarePartDPrescriberAnomalyDetection/Results

**Final report (PDF):** [report/Final_Report.pdf](report/Final_Report.pdf)

Class project for Dr. Brown, UNC Wilmington. Built in Databricks (Python, pandas, Spark, scikit-learn) with a Tableau dashboard. A scheduled Databricks Job refreshes the results monthly with the newest OIG exclusion list and writes dashboard tables to Google Sheets, which Tableau Public reads.

## Approach

1. **Data.** CMS Medicare Part D Prescribers by Provider, North Carolina, 2019 to 2021 (117,467 prescriber-years). OIG List of Excluded Individuals/Entities (LEIE) for validation only.
2. **Cleaning.** Individuals only, at least 50 claims per year (following Lozada et al., 2020), and present in at least 2 of the 3 years: 31,410 prescribers.
3. **Hidden counts.** CMS hides counts from 1 to 10 for privacy. Hidden counts are filled with 5 (as in Herland et al., 2018), or back-calculated exactly where possible (brand + generic + other = total).
4. **Features.** 12 per-year prescribing features (volume, prescriptions per patient, cost, cost per prescription, brand share, days supply, opioid rate, share of patients on opioids, long-acting opioid share, opioid days per prescription, antipsychotics in patients 65+, antibiotic rate) plus 2 change-over-time features.
5. **Peer comparison and patient-mix adjustment.** Within each specialty and year, a robust (Huber) regression removes the part of each feature explained by patient risk score, patient age, and rural vs urban location. The rest becomes a robust z-score (median and MAD, with a mean-absolute-deviation floor for zero-heavy features). Scores are averaged across years.
6. **Model.** Isolation Forest (500 trees). Local Outlier Factor as a comparison. SHAP for feature importance.
7. **Validation.** Prescribers are matched to OIG exclusions from 2022 onward (after the training data) by NPI, or by unique name and state.

## Results (North Carolina)

| | AUC | p |
|---|---|---|
| Isolation Forest, all 22 later exclusions | 0.633 | 0.015 |
| Isolation Forest, 12 fraud and controlled-substance convictions | 0.673 | 0.019 |
| Local Outlier Factor, all 22 | 0.545 | 0.232 |

Prescribers in the model's top 10% were about 2.3 times as likely to be excluded later. With only 22 exclusions, estimates are uncertain. A pre-specified alternative model (only counting unusually high values) performed worse (AUC 0.558), which suggested that sudden drops in prescribing can also be a warning sign.

## Repo layout

```
notebooks/
  00_access_test     checks Databricks can reach CMS and OIG
  01_eda             exploratory analysis and charts
  02_features        cleaning, hidden-count fills, features, patient-mix adjustment
  03_model           Isolation Forest, LOF, SHAP
  04_validate        matching to OIG exclusions, lift, AUC
  05_export          builds anonymized dashboard tables and writes them to Google Sheets
notes/
  project_log.md     every decision, finding, and source, in order
```

Data lives in a Databricks volume (`/Volumes/workspace/default/raw/`), not in this repo. `03_model` needs `%pip install shap`.

## Privacy and ethics

Being statistically unusual is not evidence of wrongdoing. Some prescribers look unusual for legitimate reasons (hospice, nursing homes, urgent care, very sick patients). No prescriber names or NPIs are published in this repo or the dashboard, and patient race and sex are not used as features.

## Status

- [x] EDA
- [x] Features
- [x] Model
- [x] Validation
- [x] Automated monthly pipeline (Databricks Job, 25th of each month: download newest OIG exclusions, revalidate, export to Google Sheets)
- [x] Tableau dashboard ([live on Tableau Public](https://public.tableau.com/app/profile/michelle.messer2966/viz/MedicarePartDPrescriberAnomalyDetection/Results), refreshes from the Google Sheet)
- [x] Writeup ([final report](report/Final_Report.pdf))
