<p align="center">
  <img src="assets/banner.png" alt="Finding Unusual Medicare Prescribers" width="100%">
</p>

<p align="center">
  <a href="https://public.tableau.com/app/profile/michelle.messer2966/viz/MedicarePartDPrescriberAnomalyDetection/Results"><img src="https://img.shields.io/badge/Live_dashboard-Tableau_Public-1A7F8E?style=for-the-badge&logo=tableau&logoColor=white" alt="Live dashboard"></a>
  <a href="report/Final_Report.pdf"><img src="https://img.shields.io/badge/Final_report-PDF-E76F51?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Final report"></a>
  <a href="notes/project_log.md"><img src="https://img.shields.io/badge/Decision_log-Markdown-0F4C5C?style=for-the-badge&logo=markdown&logoColor=white" alt="Decision log"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white" alt="Databricks">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/SHAP-explainability-0F4C5C" alt="SHAP">
  <img src="https://img.shields.io/badge/Tableau-E97627?logo=tableau&logoColor=white" alt="Tableau">
  <img src="https://img.shields.io/badge/refresh-monthly-1A7F8E" alt="Monthly refresh">
</p>

**Can public Medicare prescribing data point to prescribers who later get banned from Medicare?** We trained an unsupervised model on North Carolina Medicare Part D data (2019 to 2021) with no fraud labels, then checked it against exclusions issued by the HHS Office of Inspector General (OIG) from 2022 on, which the model never saw.

**Short answer: yes, modestly.**

| | Result |
|---|---|
| **AUC, all 22 later exclusions** | **0.633** (p = 0.015) |
| **AUC, fraud and drug convictions** | **0.673** (p = 0.019) |
| **Lift in the model's top 10%** | **2.3x** more likely to be excluded later |

With only 22 later exclusions, this is early evidence, not proof. A scheduled job reruns the test every month as OIG adds new exclusions.

Class project for Dr. Brown, UNC Wilmington, by **Michelle Messer** and **Jacob Woodard**.

---

## Results

<img src="assets/dashboard_results.png" alt="Dashboard results page: AUC 0.633, p-value 0.015, and lift by top percent" width="100%">

- **The signal sits in the top 5% to 25%,** not the extreme top 1%. With 22 cases, chance would put only 0.2 there, and the most extreme prescribers are often extreme for innocent reasons (hospice, nursing homes, urgent care).
- **It works best where it should:** fraud and drug convictions (AUC 0.673). The one patient-abuse case ranked near the bottom, which makes sense, since abuse doesn't show up in prescribing.
- **Local Outlier Factor did worse** (AUC 0.545, not significant), so Isolation Forest is the final model.
- **Robustness:** dropping the biggest driver of flags (antibiotics) barely changed anything (0.628). A pre-specified "only count unusually high" version did worse (0.558), which showed that **sudden drops in prescribing can be a warning sign too.**

## Who gets flagged and why

<img src="assets/dashboard_why_flagged.png" alt="Dashboard page showing flag rates by specialty and the main reason each prescriber was flagged" width="100%">

Opioid features drive 46% of flags and antibiotic rate drives 32% (mostly Family Practice, likely urgent care). Rural and city prescribers are flagged at the same rate, so the patient-mix adjustment works. One blind spot: **no nurse practitioners or physician assistants were flagged**, even though 6 of the 22 later-excluded prescribers were NPs or PAs. Their peer groups are likely too mixed for anyone to stand out.

## How it works

```mermaid
flowchart LR
    A["CMS Part D<br/>NC 2019-2021<br/>117,467 rows"] --> B["Clean<br/>50+ claims, 2 of 3 years<br/>31,410 prescribers"]
    B --> C["Fill hidden counts<br/>back-calculate or use 5"]
    C --> D["Peer-adjusted features<br/>same specialty and year,<br/>Huber regression on patient mix"]
    D --> E["Isolation Forest<br/>top 1% flagged<br/>SHAP explanations"]
    E --> F["Validate<br/>vs OIG exclusions<br/>from 2022 on"]
    classDef teal fill:#E8F3F1,stroke:#1A7F8E,color:#0F4C5C
    classDef orange fill:#FBE9E4,stroke:#E76F51,color:#0F4C5C
    class A,B,C,D,E teal
    class F orange
```

1. **Data.** CMS Medicare Part D Prescribers by Provider, North Carolina, 2019 to 2021. The OIG exclusion list (LEIE) is used only for validation.
2. **Cleaning.** At least 50 claims in a year (following Lozada et al., 2020) and present in at least 2 of the 3 years.
3. **Hidden counts.** CMS hides counts from 1 to 10. We back-calculate them exactly where possible (brand + generic + other = total), otherwise fill with 5 (as in Herland et al., 2018), and flag every estimate.
4. **Features.** 14 features: 12 yearly prescribing features (opioids, antibiotics, antipsychotics 65+, cost, brand share, volume, and more) plus opioid trend and volume growth.
5. **Fair comparisons.** Each prescriber is compared only to the same specialty in the same year. A robust Huber regression removes the effect of patient risk score, age, and rural location, and the rest becomes a robust z-score.
6. **Model.** Isolation Forest (500 trees) flags the most unusual 1% (315 prescribers). SHAP explains each flag.
7. **Validation.** Prescribers are matched to OIG exclusions from 2022 on by NPI, or by name and state only when the name is unique. That found 22 later-excluded prescribers.

## Automated monthly pipeline

```mermaid
flowchart LR
    O["OIG posts new<br/>exclusions monthly"] --> J
    subgraph J["Databricks Job, 25th of each month"]
        V["04_validate<br/>download, rematch,<br/>recompute"] -->|only if it succeeds| X["05_export<br/>anonymized tables"]
    end
    X --> G["Google Sheet<br/>8 tabs + run log"]
    G --> T["Tableau Public<br/>syncs daily"]
    classDef teal fill:#E8F3F1,stroke:#1A7F8E,color:#0F4C5C
    classDef orange fill:#FBE9E4,stroke:#E76F51,color:#0F4C5C
    class O,V,X,G teal
    class T orange
```

Features and the model only need to be rebuilt once a year, when CMS releases a new year of data.

## Explore the flagged prescribers

<img src="assets/dashboard_explore.png" alt="Dashboard page showing where the 22 later-excluded prescribers ranked and a table of anonymous top prescribers" width="100%">

The [live dashboard](https://public.tableau.com/app/profile/michelle.messer2966/viz/MedicarePartDPrescriberAnomalyDetection/Results) shows where each later-excluded prescriber ranked, with anonymous IDs and a specialty filter.

## Repo layout

```
notebooks/
  01_eda.ipynb          exploratory analysis
  02_features.ipynb     cleaning, hidden counts, peer-adjusted features
  03_model.ipynb        Isolation Forest, LOF, SHAP
  04_validate.ipynb     matching to OIG exclusions, AUC, lift
  05_export.ipynb       anonymized dashboard tables to Google Sheets
notes/
  project_log.md        every decision, finding, and source, in order
report/
  Final_Report.pdf      the full written report
assets/                 images for this README
```

Data lives in a Databricks volume (`/Volumes/workspace/default/raw/`), not in this repo. `03_model` needs `%pip install shap`.

## Privacy and ethics

Being statistically unusual is **not** evidence of wrongdoing. Some prescribers look unusual for legitimate reasons, such as hospice, nursing home, or urgent care work. No prescriber names, NPIs, cities, or ZIP codes are published in this repo or on the dashboard, and patient race and sex are not used as features.

## References

- Breunig, M. M., Kriegel, H.-P., Ng, R. T., & Sander, J. (2000). LOF: Identifying density-based local outliers. *ACM SIGMOD.*
- Herland, M., Khoshgoftaar, T. M., & Bauder, R. A. (2018). Big Data fraud detection using multiple Medicare data sources. *Journal of Big Data, 5.*
- Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). Isolation forest. *IEEE ICDM.*
- Lozada, M. J., Raji, M. A., Goodwin, J. S., & Kuo, Y.-F. (2020). Opioid prescribing by primary care providers. *Journal of General Internal Medicine, 35*(9).
- Lundberg, S. M., & Lee, S.-I. (2017). A unified approach to interpreting model predictions. *NeurIPS.*
- U.S. Department of Health and Human Services, Office of Inspector General. *List of Excluded Individuals/Entities (LEIE).* https://oig.hhs.gov/exclusions
- Centers for Medicare & Medicaid Services. *Medicare Part D Prescribers by Provider.* https://data.cms.gov

The full reference list is in the [final report](report/Final_Report.pdf).
