# Project log

Running notes on decisions, findings, and open questions. Add to this as we go, it becomes the backbone of the writeup.

## Setup decisions

- **Tools:** Databricks Free Edition (UNCW account) for exploring and modeling. Repo connected as a Git folder. Databricks can reach both data.cms.gov and oig.hhs.gov (tested Nov 1, both returned 200), so downloads can run from Databricks too.
- **Storage:** raw CSVs in the volume `/Volumes/workspace/default/raw/`. NC-only tables saved as `workspace.default.partd_nc_2019`, `_2020`, `_2021`.
- **Training years: 2019 to 2021.** Why:
  - Exclusions take years to happen (investigation, charges, conviction). Training on older years leaves 2022 to 2026 for exclusions to show up.
  - Three years smooths out one-off years (like 2020 with COVID) and lets us measure trends like growth.
  - Older years (2013 to 2018) skipped because opioid guidelines changed a lot, and the LEIE drops people who were later reinstated, so older data has more missing answers.
  - Idea if time allows: backtest a second window (train 2016 to 2018, check exclusions 2019+) to show the result isn't luck.
- **Starting with NC only** to keep things fast. Can scale to the whole country later.
- **Dashboard: Tableau** (only one allowed per assignment rules). Picked because it shows up more often in job postings. Tableau Public can auto-refresh from a Google Sheet, so the pipeline will write results there.

## Bugs found

- **CMS changed its catalog format.** Each year is now its own dataset with the year in the title (for example `Medicare Part D Prescribers - by Provider : 2021-12-03`), and the dates in the titles aren't consistent. `src/download.py` still searches for the old title without a year, which is probably why the first GitHub Actions run failed. Fix in Step 5.

## EDA findings (Step 1)

### Size
- NC prescribers per year: 2019: 38,147 | 2020: 38,988 | 2021: 40,332. Combined about 117k rows, 85 columns.
- Count grows each year. Open question: why? More nurse practitioners and PAs prescribing?

### Suppressed values (important for features)
- CMS hides counts between 1 and 10 for patient privacy.
- `*` in a `_Sprsn_Flag` column = value hidden because it was 1 to 10.
- `#` = value hidden so the small number can't be back-calculated from totals.
- **Blank (NaN) is not the same as 0.** 0 means none prescribed. Blank means some were prescribed (1 to 10), exact number unknown.
  - Example: a Family Practice prescriber with 151 opioid claims had blank long-acting opioid columns, meaning 1 to 10 long-acting prescriptions.
- **Decision needed:** how to treat suppressed values (0, 5 as the midpoint, or a separate "suppressed" flag). Pick one and explain why.

### Useful columns
- `Opioid_Prscrbr_Rate` and `Opioid_LA_Prscrbr_Rate`: CMS already computes opioid share as a percent.
- `Prscrbr_RUCA`: rural vs urban (1 = metro core, higher = more rural). Useful for peer groups and maps.
- `Prscrbr_Ent_Cd`: I = individual, O = organization. Probably keep individuals only.
- `Bene_Avg_Risk_Scre`: how sick a prescriber's patients are on average.
- `LIS_Tot_Clms`, `Bene_Dual_Cnt`: low-income and dual-eligible (Medicare + Medicaid) patients.
- `Prscrbr_Crdntls` is messy free text (MD vs M.D., N.P., ACNP). Use `Prscrbr_Type` for specialty instead.

### Unusual is not the same as suspicious
- **Specialty matters.** A neurosurgeon had a 61% opioid rate, which is extreme overall but likely normal for spine surgery patients. Compare doctors within their own specialty.
- **Patient mix matters.** A nurse practitioner whose patients were all low-income and dual-eligible had a cost per prescription of about $165, vs about $72 for a typical family practice prescriber. Their patients' risk score was 2.0 (most are around 1.1 to 1.3). Likely a sicker, more complex population, not fraud. Including risk score or patient mix keeps the model from flagging doctors just for treating sick or poor patients.
- **Tiny prescribers are noisy.** An ER doctor with 14 claims: one opioid prescription would be 7%. Need a minimum claims cutoff.

### Ethics
- Patient demographic columns exist (race, sex, dual status). Don't use race as a model feature: a doctor shouldn't be flagged as unusual because of who their patients are.
- Being statistically unusual is not evidence of wrongdoing. Don't publish flagged doctors by name (the pipeline hashes IDs).

### Prescribers across years
- 46,764 unique NPIs total. **31,859 (68%) appear in all 3 years**, 6,985 in 2 years, 7,920 in only 1.
- **Decision: keep prescribers who appear in at least 2 of the 3 years (Option B).** Why:
  - Two years is enough to measure change, and a sudden spike is one of the most suspicious patterns.
  - Keeps newer prescribers (lots of NPs and PAs started in 2020), the fastest-growing group.
  - Doesn't filter out short-lived patterns: someone who prescribes heavily for two years then disappears stays in.
  - 1-year prescribers dropped: a single year is too noisy and has no trend.
- **Robustness check planned:** rerun the model keeping only prescribers in all 3 years (Option A) and compare lift. If results are similar, the finding doesn't depend on this choice.

### Specialty mix
- Top 5 every year: Nurse Practitioner, Physician Assistant, Dentist, Family Practice, Internal Medicine.
- **NPs grew 15% (5,943 to 6,840) and PAs 10% (5,571 to 6,117) from 2019 to 2021.** That explains most of the growth in total prescribers.
- Dentists are the 3rd biggest group, worth a look since dentists prescribe opioids after extractions.
- The top 5 stays the same every year, so averaging across 2019 to 2021 is safe in terms of specialty mix.
- **Why we compare within specialty:** each specialty has its own normal (dentist vs family doctor vs neurosurgeon). Pooling everyone would just flag high-prescribing specialties instead of odd individuals.
- **Limitation: "Nurse Practitioner" is a messy peer group.** CMS lumps all NPs together, but a psychiatric NP, a primary care NP, and a hospital NP prescribe very differently. Some NPs may look unusual just because their setting differs from most NPs. Same likely applies to PAs. Watch for this when reviewing who gets flagged, and mention it in the writeup.

### Opioid prescribing dropped a lot
- Median opioid rate: **2019: 2.22% | 2020: 1.59% | 2021: 1.24%**, about a 44% drop in two years.
- Why it dropped: NC STOP Act (2017) limiting first-time opioid prescriptions and requiring checks of the state monitoring database, CDC opioid guidelines (2016), fewer elective surgeries and dental visits during COVID (2020), and more NPs and PAs, who tend to prescribe fewer opioids.
- We used the **median** instead of the mean because the data is skewed. A few prescribers at 60 to 90% would drag the mean up.
- **Big implication for features:** a 3% rate means something different in 2019 (a bit above typical) than in 2021 (more than double typical). Don't just average raw rates across years. Compare each prescriber to peers in the **same specialty and same year** first, then average those comparisons.
- **Feature idea: "against the trend."** If almost everyone's opioid rate dropped and a prescriber's went up, that's a strong signal.

### Opioid rate by specialty (boxplot, top 8 specialties, raw data)
- **Emergency Medicine has the highest median opioid rate** (around 15%) of the top 8. ER doctors write short opioid courses for injuries, but few prescriptions overall, so opioids are a big share. Normal for them, would be extreme for a family doctor.
- **PAs, NPs, and dentists have very wide spreads.** PA middle 50% runs from about 0 to 20%, with lots of outliers up to 100%. Dentists' median is 0 but many prescribers sit at 15%+ (post-extraction opioids). Consistent with NP/PA being mixed peer groups (different settings).
- **"Student in an Organized Health Care Education/Training Program" is a top-8 specialty.** These are residents and trainees across many specialties, so like NPs it's a mixed peer group. Add to limitations. Consider whether to keep them at all (they're supervised and often low volume).
- **OB/GYN** is tightly packed near 0 with outliers, so an OB/GYN at 25% would stand out clearly.
- Takeaway: each specialty has a completely different "normal," which is why we compare within specialty.

### Opioid groups by year
- 0 opioids: 28% (2019) to 31% to 32% (2021). Hidden 1 to 10: steady at 28 to 29%. 11+ shown: 43% to 41% to 39%. More prescribers moving to zero, consistent with the downward opioid trend.

### Missing values
- Most of the "most missing" columns are **suppression flags** (`_Sprsn_Flag`). Those are blank when nothing was hidden, so high missingness there is actually good news (e.g. `Gnrc_Sprsn_Flag` is 98% blank, generic claims are almost never hidden).
- `Opioid_LA_Prscrbr_Rate` is 67% blank: mostly prescribers with no opioids at all (can't compute a share of zero) plus suppressed small counts.
- Patient race and older age-group counts are 60 to 70% blank due to suppression, one more reason not to use race as a feature.
- `Prscrbr_St2` (address line 2) is 77% blank, irrelevant.
- **What a blank means depends on the column.** A blank can mean (1) nothing to report (a blank suppression flag = nothing hidden), (2) doesn't apply (long-acting opioid rate when there are no opioids), or (3) a hidden small number (1 to 10). This is "missing not at random": the blank itself carries information, so don't blindly fill with 0 or drop rows.
- **Every number has a "buddy" flag column.** Example: a dentist with `Brnd_Tot_Clms` blank and `Brnd_Sprsn_Flag` = `*` (1 to 10 brand prescriptions, hidden), but `Gnrc_Tot_Clms` = 74 with a blank flag (real number shown). A blank flag is the normal case.

### Missingness in the columns we'll actually use
| Column | Blank |
|---|---|
| Brnd_Tot_Clms | 42% |
| Opioid_LA_Tot_Clms | 37% |
| Opioid_Tot_Clms / Opioid_Prscrbr_Rate | 29% (same rows, rate is computed from count) |
| Antbtc_Tot_Clms | 27% |
| Tot_Benes | 8% (fewer than 11 patients) |
| Bene_Avg_Risk_Scre | ~0% (1 row) |
| Tot_Clms, Tot_Drug_Cst, Tot_Day_Suply | 0% |

- **Verified that blank opioid counts mean "1 to 10, hidden," not "none":** 30% of rows have exactly 0 opioids (zeros are reported as 0), and a separate 29% are blank. Blank-opioid prescribers have a median of 130 total claims vs 255 overall: smaller practices, but real ones writing a handful of opioid prescriptions.
- **The three opioid groups:** 30% wrote exactly 0 (shown as 0), 29% wrote 1 to 10 (hidden, blank), 41% wrote 11 or more (real count shown). So 70% wrote at least one. Filling blanks with 0 would wrongly say 59% wrote none.
- **Why it matters:** a hidden 1 to 10 barely moves the rate for a prescriber with 5,000 claims (0.02% to 0.2%) but swings it a lot for one with 60 claims (1.7% to 17%). The 50-claim cutoff removes most of the extreme cases.
- **Decision: fill hidden counts with 5 and add a "was hidden" yes/no column** (e.g. `opioid_hidden`). Why:
  - 0 would wrongly lump the 1-to-10 group in with prescribers who wrote none.
  - 5 is the midpoint of 1 to 10, the most reasonable single guess.
  - The yes/no column tells the model which values are estimates instead of hiding that.
  - Apply the same rule to every count column CMS suppresses (brand, opioid, long-acting opioid, antibiotic, patients). Only fill when the value is truly hidden, not when it doesn't apply (e.g. long-acting opioid rate when there are 0 opioids should be 0).

### Tiny prescribers
- **19% of rows have fewer than 50 claims.** A minimum claims cutoff (e.g. 50) drops about a fifth of rows, but those percentages are too noisy to trust.
- Example of the noise: a prescriber with 14 claims and 3 opioids shows a 21% rate. One patient can flip the whole percentage.
- **Decision: drop prescriber-years with fewer than 50 total claims.** Apply this per year first, then apply the 2-of-3-years rule to what's left.

#### Chart evidence: how much we don't know when counts are hidden
For prescribers with a hidden opioid count (true value 1 to 10), the possible opioid rate range for the median prescriber in each volume group:

| Total claims | Hidden prescriber-years | Possible opioid rate |
|---|---|---|
| Under 50 | 8,837 | 3.7% to 37.0% |
| 50-99 | 5,784 | 1.4% to 14.1% |
| 100-249 | 7,253 | 0.6% to 6.5% |
| 250-999 | 7,612 | 0.2% to 2.3% |
| 1,000+ | 4,308 | 0.1% to 0.5% |

- Under 50 claims, we can't tell a prescriber at 4% from one at 37%. The range shrinks fast above 50.
- About 65% of under-50 rows (8,837 of 13,512) have a hidden opioid count, so most of that group is guesswork.
- **Honest caveat:** the 50-99 group is still fairly wide (1.4% to 14.1%). The cutoff reduces the problem but doesn't remove it. That's why we also keep the "hidden" yes/no column, and why the 100-claim robustness check matters.

#### Lesson: suppression can quietly skew charts
Our first version of this chart showed the share of prescribers with an opioid rate over 20% by volume, and small prescribers looked *least* extreme (Under 50: 12.0%, 50-99: 29.6%, 100-249: 27.7%, 250-999: 17.5%, 1,000+: 6.5%). That was an artifact: the chart dropped blank (hidden) rates. A prescriber with 30 claims needs 11+ opioid prescriptions before CMS shows the count (already 37%), so among small prescribers we only see 0% or very high rates, and everyone in between disappears. The visible under-50 group was mostly zeros. Takeaway: always ask which rows a chart silently drops.

#### Why we chose 50
1. **Stable percentages.** At 50+ claims, one extra prescription moves a rate by at most 2 points. At 14 claims it moves it by 7 points, and 3 prescriptions for one patient can look like a 21% opioid rate. Below 50, percentages mostly reflect chance, not prescribing habits.
2. **Hidden counts matter less.** Our fill-with-5 rule for hidden 1 to 10 counts can be off by up to 4 or 5 prescriptions. At 50+ claims that's a small error; for tiny prescribers it can change the rate by 30+ points.
3. **Fewer false alarms.** Without a cutoff, the model would flag tiny prescribers just because their numbers bounce around, burying the real cases.
4. **It follows published research on the same data and prescriber types** (below), and sits between the CMS privacy floor (11) and the threshold OIG used in its own review (100).
5. **Little fraud risk lost.** Prescribing fraud worth investigating usually involves high volume. We'll verify this in Step 4 (see check below).

#### Research that used 50
- **Lozada, Raji, Goodwin, Kuo et al. (2020).** "Opioid Prescribing by Primary Care Providers: a Cross-Sectional Analysis of Nurse Practitioner, Physician Assistant, and Physician Prescribing Patterns." *Journal of General Internal Medicine*, 35(9), 2584-2592. ([link](https://link.springer.com/article/10.1007/s11606-020-05823-0))
  - What they did: compared opioid prescribing by NPs, PAs, and physicians using Medicare Part D data. Methods: "We selected primary care providers who prescribed at least 50 prescriptions."
  - **Why they used it:** the paper doesn't spell out a reason for 50. The goal is implied: keep prescribers with enough volume that their prescribing rates are meaningful. They acknowledged the tradeoff in their limitations: the cutoff excluded 26% of MDs, 48% of NPs, and 53% of PAs, so "we cannot generalize our findings to those who prescribed less often."
  - **Why it's the best match for us:** same data (Part D), same focus (opioids), same prescriber types (NPs, PAs, physicians).
  - **Takeaway for us:** they lost a lot of NPs and PAs with this cutoff. We should check how many NPs and PAs our cutoff drops and mention it as a limitation, same as they did. Our findings won't apply to very low-volume prescribers.

#### Other cutoffs used on this data (for context)
- **11 claims:** the floor CMS sets itself, records from 10 or fewer claims are excluded for privacy. The CDC's 2019 antibiotic prescriber study kept prescribers with 11+ antibiotic prescriptions. ([CMS methodology](https://data.cms.gov/sites/default/files/2023-05/MUP_DPR_RY23_20230424_Methodology_508.pdf), [CDC MMWR](https://www.cdc.gov/mmwr/volumes/71/wr/mm7106a3.htm))
- **100 records:** HHS-OIG's 2012 report on questionable Part D prescribing only analyzed general-care physicians with 100+ prescription records totaling $100,000+, and 100+ records for Schedule II/III analyses, focusing their review on high-volume, high-dollar prescribers. ([OIG OEI-02-09-00603](https://oig.hhs.gov/oei/reports/oei-02-09-00603.pdf))

#### Suggested writeup sentence
"We excluded prescriber-years with fewer than 50 claims, following Lozada et al. (2020), who used the same threshold in a Part D study of opioid prescribing by NPs, PAs, and physicians. Below this level, a single prescription shifts a prescriber's rates by several percentage points, making comparisons unreliable. This threshold sits between the CMS suppression floor (11 claims) and the threshold used in HHS-OIG's review of questionable Part D prescribing (100 records). Our findings therefore do not apply to very low-volume prescribers."

- **To do:** check how many NPs and PAs the 50-claim cutoff drops, and report it as a limitation.
- **Robustness check planned:** rerun with cutoffs of 11 and 100 and compare lift.
- **Note: the LEIE has no claims cutoff.** People are excluded for legal reasons (convictions, license loss, etc.), regardless of prescribing volume. OIG's 100-record threshold came from a separate 2012 analytic report, not the exclusion rules, so there's no "their cutoff" to match.
- **Check in Step 4:** after matching to the LEIE, count how many excluded prescribers fall under 11, 50, and 100 claims. If 50 drops a meaningful share of them, lower the cutoff. This shows the cutoff doesn't throw away the people we're trying to find.
- **Support for our fill-with-5 decision:** Herland, Khoshgoftaar and Bauder's Medicare fraud detection study (Journal of Big Data, 2018) also imputed 5 for suppressed counts below 11. ([J Big Data](https://link.springer.com/article/10.1186/s40537-018-0138-3)) The CDC study imputed 10 instead, as a conservative choice.

### Opioid rate within Family Practice (histogram)
- Strongly right-skewed: most prescribers are under 10%, a small tail stretches out to 60 to 90%.
- A family practice prescriber at 60%+ is far from their peers, these are the kind of cases the model should surface.
- Because the data is so skewed, regular z-scores (mean and standard deviation) get pulled around by outliers. Robust z-scores (median and MAD) or log transforms will work better.
- Note: `.hist()` silently skips blanks, so the ~1/3 of prescribers with hidden 1-to-10 opioid counts aren't in this plot.

#### Family Practice by year (same buckets, side by side)
- Median opioid rate: **2019: 2.7% | 2020: 2.4% | 2021: 2.2%**, a 17% drop (exact figure from the indexed chart).
- **Interesting:** that's much smaller than the 44% drop across all prescribers (#3). So the overall drop isn't just doctors prescribing fewer opioids. A big part is the **mix changing**: more NPs and PAs (who prescribe fewer opioids) entering the data. Good presentation point: an overall trend can partly come from who's in the group, not just behavior change.
- The spike at 0 to 0.5% grows each year (about 440 to 480 to 540): more family doctors prescribing almost no opioids.
- The tail past 10% stays thin and similar each year. The extreme prescribers don't disappear.
- **Plotting lesson:** when comparing groups, use the same bins for all of them and side-by-side panels with a shared y-axis. Overlaid see-through histograms with separate bins were unreadable.

## Step 1 complete
All exploration done. Next: Step 2, turn these findings into features.



## Step 2: Features (decisions so far)

Each feature is compared to peers in the same specialty and same year (robust z-score), then averaged across a prescriber's years.

### A. How much they prescribe (all kept)
1. **Prescription volume** `log(Tot_Clms)`: "pill mill" practices write far more prescriptions than peers. Log because volume is very skewed.
2. **Prescriptions per patient** `Tot_Clms / Tot_Benes`: many prescriptions per patient can mean overprescribing or billing for drugs patients don't need.
3. **Total drug cost** `log(Tot_Drug_Cst)`: fraud is about money.
- **Overlap to test later:** volume and total cost likely move together. Check correlation (above ~0.9 = mostly redundant) and run the model with and without one.

### B. What kind of drugs (all kept)
4. **Cost per prescription** `Tot_Drug_Cst / Tot_Clms`: steering patients to expensive drugs can point to kickbacks.
5. **Brand-name share** `Brnd_Tot_Clms / Tot_Clms`: kickback schemes usually push brand-name drugs.
6. **Days supply per prescription** `Tot_Day_Suply / Tot_Clms`: unusually long supplies can mean more pills going out than patients need.
- **Overlap to test later:** brand share and cost per prescription overlap but catch different things. Cost can be high for legit reasons: sicker patients, or specialty drugs (cancer, HIV, MS, hepatitis C) that are expensive even as generics. Comparing within specialty handles some of this (oncologists only vs oncologists), and the risk score covers patient sickness.

### C. Opioids (first four all kept)
7. **Opioid rate** `Opioid_Tot_Clms / Tot_Clms` (filled counts, recomputed): classic diversion signal.
8. **Share of patients on opioids** `Opioid_Tot_Benes / Tot_Benes`: #7 counts prescriptions, this counts people. A few patients with many refills vs many patients each getting opioids are different patterns.
9. **Long-acting opioid share** `Opioid_LA_Tot_Clms / Opioid_Tot_Clms`: long-acting opioids carry higher overdose and diversion risk. 0 when there are no opioids (doesn't apply), not 5.
10. **Opioid days per prescription** `Opioid_Tot_Suply / Opioid_Tot_Clms`: the NC STOP Act limits first-time opioid prescriptions to 5 to 7 days.

#### Why we weight opioids heavily on purpose
Four of our features are about opioids, so the model gives opioid patterns extra weight. This is a deliberate choice. Writeup sentence: "We intentionally included four opioid features because opioid diversion is a major focus of prescribing fraud enforcement."

Evidence:
- **HHS-OIG has tracked questionable opioid prescribing in Part D every year.** In 2019 (inside our training window), OIG identified 142 prescribers with questionable opioid prescribing, defined as ordering opioids for the highest numbers of patients at serious risk of misuse or overdose (more than 3 standard deviations above the mean, top 0.3%). They ordered 74,820 opioid prescriptions costing Part D $22.1 million. About a third were NPs or PAs. ([OIG OEI-02-20-00320, Aug 2020](https://oig.hhs.gov/oei/reports/OEI-02-20-00320.pdf))
  - The count dropped from 401 (2016) to 282 (2017) to 198 (2018) to 142 (2019), matching the downward opioid trend we saw in NC.
  - The fact that a third were NPs or PAs supports keeping those prescriber types in our data.
- **OIG's earlier report** found about 400 prescribers in 2016 with questionable opioid prescribing for patients at serious risk, patterns "far outside the norm" that "warrant further scrutiny." ([OIG OEI-02-17-00250, Jul 2017](https://oig.hhs.gov/reports/all/2017/opioids-in-medicare-part-d-concerns-about-extreme-use-and-questionable-prescribing/))
- **Opioid diversion is a standing category in DOJ's yearly National Health Care Fraud Takedown.** The June 2026 takedown charged 36 defendants, including 28 licensed medical professionals, over illegal diversion of prescription opioids and other controlled substances. ([DOJ, Jun 2026](https://www.justice.gov/opa/pr/national-health-care-fraud-takedown-results-455-defendants-charged-connection-over-65))
- **OIG's method is similar to ours:** they flag prescribers far above the norm (3+ standard deviations). We do the same idea but within specialty and with robust z-scores.

#### Check after modeling
Look at each flagged prescriber's top reasons. If nearly every flag is opioid-driven, the model is effectively an opioid detector, mention that in the writeup. A mix of reasons (cost, brand share, opioids) means the other features matter too.

### C (continued). Other drug classes (both kept for now)
11. **Antipsychotics in patients 65+** `Antpsyct_GE65_Tot_Clms / GE65_Tot_Clms`: antipsychotics are sometimes overused in older adults, especially nursing home residents with dementia, to sedate rather than treat a real need. Adds a non-opioid kind of signal. Mostly 0 for prescribers with few older patients.
   - Evidence: OIG found slightly over half of Medicare-paid antipsychotic claims for elderly nursing home residents should not have been covered (unaccepted uses or no documentation), and 88% were for patients with dementia, a group the FDA warns faces higher risk of death from these drugs. ([OIG news release, Jun 2011, report OEI-07-08-00150](https://oig.hhs.gov/newsroom/news-releases-articles/overmedication-nursing-home-patients-troubling/))
   - A later OIG report found about 80% of long-stay nursing home residents were prescribed a psychotropic drug (2011-2019), and that Part D claims lack diagnosis codes, limiting oversight. ([OIG, Long-Term Trends of Psychotropic Drug Use in Nursing Homes](https://oig.hhs.gov/reports/all/long-term-trends-of-psychotropic-drug-use-in-nursing-homes))
12. **Antibiotic rate** `Antbtc_Tot_Clms / Tot_Clms`: more of a care-quality issue than fraud, but kept for now.
   - **Our hypothesis ("careless prescriber"):** a prescriber who overprescribes in one area may overprescribe across the board, not just opioids. If that's true, antibiotic rate should correlate with opioid rate and help the model.
   - **Test:** check the correlation between the antibiotic and opioid z-scores, and use SHAP after modeling to see how much the model actually relies on #11 and #12. If they contribute nothing, drop them.

#### Feature importance plan
- Use **SHAP** to see which features drive each prescriber's anomaly score. SHAP's TreeExplainer works with scikit-learn's Isolation Forest.
- Use it to answer: are volume and total cost redundant? Do brand share and cost per prescription both matter? Do antipsychotics and antibiotics add anything? Is the model mostly an opioid detector?

### D. Change over time (both kept)
13. **"Against the trend" (opioids):** opioid-rate z-score in last year minus first year. Almost everyone cut back on opioids 2019 to 2021, so someone rising relative to peers is moving opposite to everyone else.
14. **Volume growth:** volume z-score in last year minus first year. A sudden jump relative to peers is a common pattern when a scheme starts.
- Use **z-score changes, not raw changes**, because everyone's opioid rate dropped. A raw drop could still mean cutting back slower than peers.
- Prescribers with only 2 years (Option B) get last minus first of the two years they have, a smaller window.
- **Limitation, legit reasons for a jump:** finishing residency or ramping up a new practice, taking over a retiring doctor's patients, going from part-time to full-time, or shifting into hospice/palliative care or pain management (more opioids, for good reason). Some flagged "growth" will be career changes, not fraud.

### E. Patient mix: adjust with regression (Way 2)
These describe who the patients are, not what the prescriber did. Goal: don't flag a prescriber just for treating sicker or older patients.

**Decision: regression adjustment.** For each behavior feature (1 to 12), within each specialty and year:
1. Fit a **robust regression**: feature ~ patient risk score + average patient age.
2. Take each prescriber's **residual** (actual minus expected given their patients).
3. Turn residuals into **robust z-scores** (median and MAD) within that specialty-year.
4. Average each prescriber's z-scores across their years. The change features (13, 14) are built from these adjusted z-scores, so they're adjusted too.

Each feature then means: "how far above what we'd expect for a prescriber with patients this sick and this old?"

**What goes in the regression:**
- **Risk score** (`Bene_Avg_Risk_Scre`): yes, medical need.
- **Average patient age** (`Bene_Avg_Age`): yes, older patients take more medications (partly captured by risk score already).
- **Low-income share** (`LIS_Tot_Clms / Tot_Clms`): **no, explanation only.** Some fraud schemes deliberately recruit Medicare and Medicaid beneficiaries for prescriptions they don't need. Adjusting for low-income share could hide those schemes. OIG testimony describes "recruiters" who target drug-seeking patients and "offer them money for the use of their Medicare or Medicaid numbers," and pharmacies "paying patients with cash or narcotics to fill illegitimate and expensive prescriptions." ([OIG Senate testimony, Cantrell and Wright, Jun 2013](https://www.oig.hhs.gov/documents/testimony/133/20130624_-_Cantrell.pdf)) Note: the testimony is about Medicare/Medicaid beneficiaries generally, not low-income share specifically, so frame this as a precaution, not a proven pattern.

- **Rural vs urban** (`Prscrbr_RUCA`): **yes, added.** Rural prescribers often see sicker patients with less access to specialists, so a rural family doctor may handle things an urban one would refer out. Encode as metro (RUCA 1 to 3) vs non-metro (RUCA 4 to 10), following the standard USDA RUCA groupings. Check how many prescribers have a missing RUCA code before fitting.

**Chart evidence for adjusting by risk score** (prescribers with 50+ claims, median by patient risk group):

| Risk group | Prescriptions per patient | Cost per prescription |
|---|---|---|
| Healthier (under 1) | 2.8 | $55 |
| Average (1 to 1.5) | 3.9 | $68 |
| Sicker (1.5 to 2.5) | 4.0 | $77 |
| Much sicker (2.5+) | 4.0 | $79 |

- Sicker patients get about 40% more prescriptions and about 40% pricier ones. Most of the jump is from healthier to average, then it levels off.
- Without adjusting, the model would flag prescribers just for having sick patients.
- Note: an earlier hexbin version (risk score vs cost per prescription, log scale) looked almost flat and was hard to read. The grouped bar version is clearer and shows both effects.

**Chart evidence for adding rural/urban** (median opioid rate, all prescribers, raw data):

| Year | Metro (RUCA 1-3) | Non-metro (RUCA 4-10) | Non-metro vs metro |
|---|---|---|---|
| 2019 | 2.1% | 2.7% | 1.3x |
| 2020 | 1.4% | 2.2% | 1.6x |
| 2021 | 1.0% | 1.9% | 1.9x |

- Non-metro prescribers have a higher median opioid rate every year.
- The gap is growing: metro dropped about 50% from 2019 to 2021, non-metro only about 30%.
- **Caveat:** this doesn't separate specialty mix. Rural areas likely have more primary care and fewer specialists, which could explain part of the gap. That's exactly why rural/urban goes into the regression within each specialty-year instead of being judged from this chart alone.

**Example of why low-income share stays out of the adjustment:** two family doctors with equally sick patients (risk score 1.3). Doctor A: 20% low-income patients, 3% opioid rate. Doctor B: 90% low-income patients, 25% opioid rate. Without adjusting for low-income share, B is a huge outlier and gets flagged. If we adjusted for it, the regression would learn "low-income-heavy practices prescribe more," expect maybe 15% for B, and B might not get flagged. That would excuse the exact pattern a patient-recruiting scheme would create. Risk score is different: it comes from diagnoses, so it reflects real medical need. Low income by itself is not a medical need. Use low-income share after flagging, to explain results ("flagged, 90% low-income patients, patients not sicker than average").

**Final regression:** feature ~ risk score + average patient age + rural/urban

**Why Way 2 over risk tiers (Way 1):** smoother and more precise, no arbitrary cutoff, doesn't halve peer groups. Presenting to a technical audience.

**Technical details:**
- **Use robust regression (`HuberRegressor`), not OLS.** OLS gets pulled toward outliers, and outliers are who we're looking for. Extreme prescribers could tilt the line toward themselves and hide.
- **Small groups:** specialties with fewer than ~30 prescribers in a year get pooled into "Other" before fitting.
- **Check it worked:** after adjusting, features should have ~0 correlation with risk score and age. Good slide.
- **Robustness check:** compare against Way 1 (specialty x year x risk tier above/below median) later.

## Step 2: Build (results)

### Section 1: Cleaning (notebook `02_features`)
| Step | Rows | Prescribers |
|---|---|---|
| Start (NC 2019 to 2021) | 117,467 | 46,764 |
| Individuals only | 117,467 | 46,764 |
| 50-claim cutoff (per year) | 95,118 (dropped 22,349, 19%) | |
| At least 2 of 3 years | 88,136 | 31,410 (67% of start) |

- **Every row was already an individual (`I`).** No organizations in the NC Part D provider files for these years, so that filter changed nothing. Keep it in the code anyway, in case the national data or later years include organizations.
- **Who the filters dropped** (unique prescribers, before vs after cutoff + 2-year rule):

| Specialty | Before | After | Kept |
|---|---|---|---|
| Dentist | 4,138 | 1,989 | 48.1% |
| Nurse Practitioner | 7,856 | 5,443 | 69.3% |
| Physician Assistant | 6,886 | 5,121 | 74.4% |
| Internal Medicine | 3,999 | 3,029 | 75.7% |
| Family Practice | 3,881 | 3,268 | 84.2% |

  - **Dentists lose over half.** Most dental patients aren't on Medicare, so many dentists have few Medicare claims. Our dentist results only apply to dentists with a meaningful Medicare practice. Limitation.
  - **NPs and PAs keep about 70 to 75%**, much more than Lozada et al. (2020), whose 50-prescription cutoff kept only about 52% of NPs and 47% of PAs. Their study was national and primary-care only, so not a direct comparison, but our cutoff costs less than we feared.
  - Family practice keeps the most (84%): high-volume Medicare prescribers.
- Saved cleaned data to `/Volumes/workspace/default/raw/partd_nc_clean.parquet`.
- **Databricks gotcha:** `.toPandas()` attaches hidden query metadata (`df.attrs`) that breaks `to_parquet`. Fix: `df.attrs = {}` before saving.

### Section 2: Filling hidden counts (cleaned data, 88,136 rows)
**What's hidden after cleaning:**
- Brand: 56,074 shown, 14,848 `*` (1 to 10), **17,214 `#`** (hidden to prevent back-calculation, can be large). Generic almost always shown (only 312 hidden).
- Other drugs: 19,780 `*`, 12,586 `#`. 65+ claims: 6,851 `#`, 358 `*`. Antipsychotics 65+: 23,229 `*`.
- Blank share: other 36.7%, brand 36.4%, long-acting opioids 35.8%, opioid patients 32.2%, antipsychotics 26.4%, opioid claims and opioid supply 25.5%, antibiotics 21.7%, 65+ claims 8.2%, low-income claims 6.5%, patients 1.0%.

**Checks before filling:**
- **Brand + generic + other = total claims, exactly, in 100% of the 55,766 rows where all three are shown.** So hidden brand counts can be back-calculated.
- Brand/other flag combinations: brand `#` always pairs with other `*` (17,214), never with other `#`. Brand `*` pairs with other `#` (12,538), other `*` (2,306), or other shown (4). Brand shown with other hidden: 308.
- So for brand `#`: brand = total − generic − 5 (other is 1 to 10), off by at most 4 or 5. Exact when other is shown.
- 0 opioid claims (21,353 rows): long-acting is reported as 0 (never blank), but opioid patients is blank in 702 of them. Set to 0, since there can't be opioid patients without opioid claims.

**Fill rules (decided):**
| Column | Rule |
|---|---|
| Brand | Shown: keep. Other shown: total − generic − other (exact). `*`: 5. `#`: total − generic − 5 |
| Opioid claims | Blank: 5 |
| Opioid patients | Blank: 5, capped at opioid claims. 0 if no opioids |
| Long-acting opioids | Blank: 5, capped at opioid claims. 0 if no opioids |
| Antibiotics | Blank: 5 |
| Antipsychotics 65+ | `*`: 5 |
| Total patients | Blank: 5 |
| Opioid days supply, 65+ claims | Leave blank (can't be guessed well). Prescribers get the typical value for their peer group in section 3 |

Each filled column gets a yes/no `_hidden` column. Planned: don't feed these into the model, use them to check results.

**Fill results:**
| Value estimated | Share of rows |
|---|---|
| Brand | 36.4% (about 19.5 points of that are `#` back-calculated, off by at most 4 or 5; about 17 points are `*` filled with 5) |
| Long-acting opioids | 35.8% |
| Opioid patients | 31.4% |
| Antipsychotics 65+ | 26.4% |
| Opioid claims | 25.5% |
| Antibiotics | 21.7% |
| Total patients | 1.0% |

- Left blank on purpose: opioid days supply in 22,462 rows (the rows with hidden opioid claims), 65+ claims in 7,209 rows (6,851 `#` + 358 `*`).
- Check passed: 0 blanks left in any filled column.

### Section 3: Raw features (per prescriber-year)
- 12 raw features built. Volume, total cost, **prescriptions per patient, and cost per prescription are on a log scale** (cost per prescription ranged from $1.83 to $61,080, median $70; prescriptions per patient from 1 to 206).
- "Doesn't apply" = 0: long-acting share and opioid days are 0 when there are no opioids; antipsychotic share is 0 when there are no 65+ claims.
- **Bug caught in the sanity check: "guess divided by a guess."** When opioid claims were hidden (filled with 5) and long-acting was also hidden (filled with 5), long-acting share came out as 100% for about a quarter of prescribers (average share 0.29). Fix: long-acting share is blank (unknown) when opioid claims are hidden. After the fix the average is 0.04, median 0.
- Left blank (unknown, gets the typical value later): long-acting share and opioid days in 22,462 rows (hidden opioid claims), antipsychotic share in 7,209 rows (hidden 65+ claims).
- Sanity check passed: no shares above 1, no negative values. Median days per prescription 35 (mostly 30-day fills), median opioid rate 2% (matches EDA).

### Section 4: Adjustment for patient mix + peer comparison
- **Peer groups:** about 50 specialties per year with 30+ prescribers (2019: 49, 2020: 50, 2021: 50). 1,102 rows (about 1%) pooled into "Other".
- **Rural/urban:** 21 rows missing a RUCA code, counted as metro. No missing risk scores or ages.
- **Method:** for each specialty-year and each of the 12 features, Huber regression on risk score + age + rural (adjusters standardized), residual = actual minus expected, then robust z-score (median/MAD, clipped at ±10). Unknowns (22,462 long-acting share and opioid days, 7,209 antipsychotic share) set to z = 0 ("assume typical"). Runs about 2 minutes on Databricks Free Edition.
- **Check passed:** after adjusting, correlations between every adjusted feature and risk score, age, and rural are all between -0.07 and +0.07 (most under ±0.04). Patient mix no longer drives the features.
- **Before vs after** (correlation with risk score / age / rural; before = raw features across all prescribers, after = adjusted z-scores):

| Feature | Before (risk, age, rural) | After (risk, age, rural) |
|---|---|---|
| Antipsychotic share | 0.011, **−0.378**, −0.021 | 0.066, −0.066, 0.002 |
| Cost per prescription | **0.224**, −0.096, −0.065 | 0.027, −0.002, −0.014 |
| Long-acting share | **0.204**, 0.072, −0.017 | 0.038, 0.032, −0.013 |
| Volume | −0.061, **0.150**, 0.094 | 0.010, −0.041, −0.006 |
| Opioid days per prescription | −0.009, **0.142**, 0.062 | 0.032, −0.033, −0.009 |
| Antibiotic rate | **−0.110**, 0.087, 0.051 | −0.009, −0.067, 0.008 |
| Opioid rate | 0.013, −0.052, −0.018 | 0.029, −0.036, −0.030 |

  - Biggest before: antipsychotic share vs patient age (−0.38). Likely specialty mix: psychiatry patients on Medicare skew younger (many qualify through disability), and psychiatrists prescribe the most antipsychotics.
  - Opioid rate barely related to patient mix even before adjusting. Prescriptions per patient vs risk was also small (0.023), contrary to our guess.
  - Caveat: the "before" numbers pool all specialties, so part of the drop comes from comparing within specialty and year, not just the regression. Present it as "after specialty + patient-mix adjustment".
  - Not exactly 0 because Huber is robust on purpose (doesn't force residuals to be perfectly uncorrelated like OLS would), the z-scores use medians and are clipped, and unknowns were set to 0 afterward. The largest leftovers: antipsychotic share with risk (+0.066) and age (−0.066), antibiotic rate with age (−0.067).

### Section 5: One row per prescriber + a scaling fix
- Averaged the 12 adjusted z-scores across each prescriber's years. Added two change features: `opioid_trend` = z opioid rate (last year − first year), `volume_growth` = z volume (last − first). Both relative to peers, so they capture "against the trend" and sudden jumps. Result: 31,410 prescribers, 14 model features, saved to `/Volumes/workspace/default/raw/prescriber_features.parquet`.
- **Problem found: zero-heavy features piled up at the ±10 cap.** In many specialties most prescribers have 0 antipsychotics / long-acting opioids / opioids, so the MAD collapses toward 0 and anyone with even a little looks extreme. Share of prescriber-year rows at the cap (before fix): antipsychotic share 12.4%, long-acting share 7.2%, opioid rate 4.8%, antibiotic rate 2.9%, opioid patient share 2.4%, opioid days 1.4%, all others ≤0.4%. A capped feature can't tell 2 prescriptions from 200.
- **Fix:** scale = max(MAD × 1.4826, mean absolute deviation × 1.2533). The mean-absolute-deviation fallback is a standard rule for when the MAD is near zero, and it doesn't collapse on zero-heavy data.
- **Correlation check rerun after the scaling fix** (adjusted z vs risk / age / rural): all within ±0.07 except **antipsychotic share vs patient age: −0.178** (was −0.066 with the old capped z-scores, −0.378 before adjusting). Long-acting share vs risk is 0.073.
  - Why antipsychotics went up after the fix: the old version capped 12% of rows at 10, which squashed real differences and hid the leftover link with age. With proper scaling, the leftover shows.
  - Still a big improvement from −0.378. Likely cause: within specialties (especially psychiatry), practices with younger Medicare patients (many on Medicare through disability) prescribe more antipsychotics, and a linear Huber fit on mostly-zero data doesn't fully capture it.
  - Plan: note as a limitation, and use SHAP after modeling to see whether antipsychotic share drives many flags. If it does, look at whether flagged prescribers just have younger patients.
- **Scaling fix confirmed** (saved prescriber table, 31,410 prescribers): share at the ±10 cap is now under 0.5% for every feature (antipsychotic share 0.48%, opioid rate 0.18%, opioid days 0.15%, opioid patient share 0.12%, opioid trend 0.11%, long-acting share 0.10%, antibiotic rate 0.10%, all others ≤0.04%). Before the fix, up to 12.4% of rows were capped. (Note: before = per prescriber-year rows, after = per prescriber averages, so not a perfectly like-for-like comparison, but the drop is clear.)

## Step 3: Model (notebook `03_model`)
### Isolation Forest (first run)
- Settings: 500 trees, max_samples 256, random_state 42, on the 14 model features. anomaly_score = −score_samples (higher = more unusual). Flagged = top 1% = **315 prescribers**.
- **Flagged by specialty (count):** Family Practice 120, Emergency Medicine 36, Internal Medicine 23, OB/GYN 15, Ophthalmology 14, Dermatology 10, Pharmacist 9, Cardiology 9, Gastroenterology 7, Urology 6.
  - Family Practice is 38% of flags but about 10% of prescribers (3,268 of 31,410). Possible reason: some "family practice" prescribers may actually run pain clinics, making the peer group mixed (like NPs). Checking flag rate by specialty next.
- **Top of the list:** mostly opioid-driven. Cardiologists and endocrinologists with opioid rate at the +10 cap (normally near-zero opioid specialties; one cardiologist averages ~27,500 claims/year), ER doctors with high long-acting share and antipsychotics (unusual for the ER), and one internal medicine prescriber flagged for a large opioid *drop* vs peers (opioid trend −8.1), which could reflect cutting back after scrutiny. Worth checking at validation.
- **Top 20 with full reasons** (patterns):
  - **Opioids far outside the specialty's norm** dominate: cardiologists, endocrinologists, allergists, an OB/GYN, and a pharmacist with opioid rate and patients on opioids at the +10 cap, often with long-acting share and opioid days also high. These specialties normally prescribe almost no opioids.
  - **Opioids + antipsychotics in older patients + many prescriptions per patient** show up together repeatedly (an endocrinologist, cardiologists, ER doctors, a general surgeon). Possible innocent explanation: prescribers who mainly serve nursing homes or hospice, where long-term opioids, antipsychotics, and many medications per patient are common. CMS specialty is self-reported, so e.g. a cardiologist working as a nursing home medical director would look like this. Worth checking at validation; also a candidate limitation.
  - **ER doctors** flagged for long-acting opioids, long opioid supplies, and many prescriptions per patient: ER care is short-term, so chronic-prescribing patterns are unusual for the specialty.
  - **Not purely opioids:** antibiotic rate (an allergist), days per Rx and Rx per patient (internal medicine, family practice), total cost also appear.
  - Many top cases hit the +10 cap on several features at once, so ranking among the very top is partly driven by how many features are extreme, not how extreme.
- **Flag rate by specialty** (overall 1%; specialties with 100+ prescribers): Pharmacist 5.7% (9 of 159), Infectious Disease 4.0%, **Family Practice 3.7% (120 of 3,214)**, Emergency Medicine 3.2%, Endocrinology 2.9%, Ophthalmology 2.8%, Dermatology 2.6%, Nephrology 2.0%, Urology 1.9%, Anesthesiology 1.9%, OB/GYN 1.9%, Neurology 1.7%, Cardiology 1.7%, Gastroenterology 1.7%, Psychiatry & Neurology 1.4%. NPs and PAs are not in the top 15 despite being mixed peer groups.
- **#1 reason per flag:** antibiotic rate 101 (32%), opioid rate 75, opioid trend 25, antipsychotics 20, long-acting share 19, opioid days 17, Rx per patient 16, days per Rx 16, brand share 10, patients on opioids 8, cost per Rx 3, volume growth 3, total cost 2. **Opioid-driven: 46% of flags.**
  - Not just an opioid detector. But **antibiotic rate is the single biggest driver**, even though it's the feature we nearly dropped (more of a care-quality issue than fraud). To check: which specialties the antibiotic flags come from (Family Practice?), SHAP importance, and whether antibiotic-driven flags actually match OIG exclusions. Robustness check: rerun without antibiotic rate and compare lift.
- **Second method, Local Outlier Factor (50 neighbors):** rank agreement with Isolation Forest (Spearman) 0.56; **81 of 315 (26%) flagged by both.** Moderate agreement, expected since the methods define "unusual" differently (global isolation vs local density). The 81 consensus prescribers are the strongest cases. Validation will compare lift for both methods.
- **Antibiotic-driven flags come almost entirely from Family Practice: 87 of 101** (then Internal Medicine 4, Ophthalmology 2, Pharmacist 2, Nephrology 2, others 1 each). That's 87 of Family Practice's 120 flags (73%), which explains why Family Practice is over-flagged.
  - Likely cause: a mixed peer group. Some prescribers registered as Family Practice probably work in **urgent care**, where antibiotics are a much bigger share of prescribing than in regular primary care. Same problem as pain clinics or NPs: the specialty label hides different kinds of practice.
  - Validation will show whether these antibiotic-driven Family Practice flags match OIG exclusions. If not, rerun without antibiotic rate (robustness check already planned).
- **SHAP (TreeExplainer on the Isolation Forest), mean |SHAP|:**

| Feature | All prescribers (sample of 3,000) | Flagged only (315) |
|---|---|---|
| Antibiotic rate | 0.206 | **0.830** |
| Opioid rate | 0.180 | 0.672 |
| Days per Rx | 0.159 | 0.662 |
| Opioid days per Rx | 0.164 | 0.650 |
| Rx per patient | 0.166 | 0.624 |
| Patients on opioids | 0.199 | 0.623 |
| Total cost | 0.162 | 0.558 |
| Cost per Rx | 0.172 | 0.554 |
| Long-acting share | **0.255** | 0.493 |
| Volume | 0.172 | 0.445 |
| Antipsychotics 65+ | 0.253 | 0.383 |
| Opioid trend | 0.169 | 0.361 |
| Brand share | 0.161 | 0.316 |
| Volume growth | 0.211 | 0.198 |

  - **The model uses all 14 features**, no single one dominates. Expected for Isolation Forest, which splits on random features.
  - **For the flags, antibiotic rate matters most (0.83)**, then a cluster of opioid and prescribing-volume features (0.55 to 0.67). Matches the "#1 reason" count.
  - Long-acting share and antipsychotics matter most across *all* prescribers but less for the flags: they make many prescribers a little unusual, rather than a few extremely unusual.
  - **Volume and total cost both matter (0.45, 0.56)**, so they aren't simply redundant from the model's point of view. Volume growth matters least.
- Saved scores to `/Volumes/workspace/default/raw/prescriber_scores.parquet` (31,410 prescribers).

## Step 4: Validate against OIG exclusions (notebook `04_validate`)
- Downloaded the LEIE (`UPDATED.csv`, Nov 2026): **84,224 exclusions** nationally. Includes businesses (pharmacies, home health agencies, DME companies) as well as individuals.
- **Only 11% of records have an NPI** (8% in NC). Missing NPIs show as "0". So matching by NPI alone would miss most exclusions; **name + state matching is essential**, not just a backup.
- **NC: 1,848 exclusions total, 243 since 2022** (our test window). By year: 2017: 70, 2018: 105, 2019: 24, 2020: 44, 2021: 59, 2022: 41, 2023: 79, 2024: 32, 2025: 49, 2026: 42.
- **Expect few matches.** Many of the 243 will be nurses, aides, or businesses, not Part D prescribers. A small number of matched exclusions limits statistical power, so report counts alongside lift and be cautious about strong claims.
- **First matching run:** 22 prescribers in our data were excluded from 2022 onward (18 by NPI, 4 by unique name + state). **0 of them are in the top 1%** for either Isolation Forest or LOF.
  - But Isolation Forest ranks them higher than random: 2 of 22 in the top 5% (≥95th pct), 5 in the top 10%, 10 in the top 25%, 15 in the top half. Average percentile about 63 (random = 50), roughly AUC 0.63. LOF: average percentile about 55 (roughly AUC 0.55), weaker.
  - Exclusion types among the 22: 1128a1 (conviction related to Medicare/Medicaid), 1128b4 (license revoked/suspended), 1128a3 (felony health care fraud), 1128a4 (felony controlled substance conviction), 1128a2 (patient abuse/neglect). The one patient-abuse case (a cardiologist) ranks at the 5th percentile, which makes sense: patient abuse wouldn't show up in prescribing data.
  - Highest-ranked matches: two PAs (98th, 97th pct) flagged for long-acting opioids and opioid rate, a pathologist (95th) with high opioid rate (unusual specialty for opioids), a dentist (94th) with high volume and cost.
  - **Bug found:** "removed (excluded before 2022): 112" is too high. The removal step matched pre-2022 exclusions by name even when names weren't unique (common names like "SMITH|JOHN|NC"), so it likely removed innocent prescribers. Fixing to use the same rules as matching (NPI, or name unique on both sides), then rerunning.
  - Small sample (22) limits power; report counts with every lift number.
- **Removal bug fixed:** pre-2022 exclusions now removed only by NPI or unique name. Removed dropped from 112 to **50**, so 62 innocent prescribers with common names are back in. Final validation set: **31,360 prescribers, 22 excluded from 2022 on** (baseline rate 0.070%). The 22 matches didn't change.

### Headline result
| Method | Top % | Prescribers | Excluded | Lift | Share of all 22 excluded |
|---|---|---|---|---|---|
| Isolation Forest | 1 | 315 | 0 | 0.00 | 0% |
| Isolation Forest | 5 | 1,568 | 2 | 1.82 | 9.1% |
| Isolation Forest | **10** | 3,139 | **5** | **2.27** | 22.7% |
| Isolation Forest | 25 | 7,837 | 10 | 1.82 | 45.5% |
| LOF | 1 | 314 | 0 | 0.00 | 0% |
| LOF | 5 | 1,564 | 1 | 0.91 | 4.5% |
| LOF | 10 | 3,134 | 3 | 1.36 | 13.6% |
| LOF | 25 | 7,836 | 7 | 1.27 | 31.8% |

- **Isolation Forest: AUC = 0.633, p = 0.015** (one-sided Mann-Whitney). A modest but statistically significant signal: excluded prescribers are ranked higher than chance.
- **LOF: AUC = 0.545, p = 0.232.** Not significant. Isolation Forest is the better method here.
- **No exclusions in the top 1%.** The signal shows up in the top 5 to 25%, not in the extreme tail. Prescribers in the top 10% were about 2.3x as likely to be excluded later.
- **How to say it honestly:** "The model ranked prescribers who were later excluded significantly higher than chance (AUC 0.63, p = 0.015), but with only 22 exclusions the estimate is uncertain, and it did not concentrate them in the top 1%." Don't claim it "finds fraudsters."
- Why the top 1% has no hits (possible reasons): (1) the most extreme prescribers may be legitimately different (nursing home, hospice, urgent care, pain clinics registered under other specialties); (2) many exclusions are for things that don't show in prescribing (license issues, patient abuse); (3) 22 is too few to expect hits in a group of 315 (random expectation is 0.2).

### Split by exclusion type (exploratory, small groups)
| Group | Method | n | Avg percentile | AUC | p |
|---|---|---|---|---|---|
| Fraud / drug convictions (1128a1, a3, a4) | Isolation Forest | 12 | 67.3 | **0.673** | **0.019** |
| Fraud / drug convictions | LOF | 12 | 51.3 | 0.513 | 0.439 |
| License revoked/suspended (1128b4) | Isolation Forest | 9 | 64.4 | 0.644 | 0.067 |
| License revoked/suspended | LOF | 9 | 63.8 | 0.639 | 0.075 |
| Patient abuse (1128a2) | Isolation Forest | 1 | 4.8 | n/a | n/a |
| Patient abuse | LOF | 1 | 9.0 | n/a | n/a |

- **Isolation Forest does best on fraud and drug convictions (AUC 0.67, p = 0.019)**, the exclusions prescribing data should plausibly reveal. Higher than its overall AUC (0.63).
- License actions: similar direction (0.64) but not significant with 9 cases. Licenses get pulled for many reasons, some prescribing-related.
- The one patient-abuse case ranks near the bottom (5th percentile), as expected: abuse doesn't show in prescribing data.
- LOF shows no signal for fraud/drug convictions (0.51).
- Caveat: 12 and 9 cases are small; treat as supporting evidence, not proof.

### Robustness check: Isolation Forest without antibiotic rate
Same settings and seed, 13 features instead of 14 (fit in `03_model`, scores saved to `prescriber_scores_noabx.parquet`).

| Model | AUC (all 22) | p | AUC (fraud/drug 12) | Excluded in top 10% | Lift top 10% |
|---|---|---|---|---|---|
| With antibiotics | 0.633 | 0.015 | 0.673 | 5 | 2.27 |
| Without antibiotics | 0.628 | 0.019 | 0.670 | 5 | 2.27 |

- **Practically identical.** Antibiotic rate neither helps nor hurts finding later exclusions. The result doesn't depend on that feature.
- Since antibiotics drove about a third of the flags (mostly Family Practice, likely urgent care) without adding any validation signal, those flags are probably "different kind of practice" rather than useful leads.

### Attempt: tuning set from 2019-2021 exclusions (Option B)
- Plan: tune model ideas on prescribers excluded 2019-2021, keep the 2022+ exclusions as an untouched final test. Labels built in `04_validate`; only tuning labels saved for `03_model` (`labels_dev.parquet`), so the model notebook can't see test labels.
- **Result: only 6 prescribers in the tuning set** (2019-2021). 22 in test, 44 matched to pre-2019 exclusions (dropped as likely false matches or otherwise unusual), 0 overlaps.
- Tuning AUCs: Isolation Forest 0.363, no-antibiotics 0.383, LOF 0.436. **Meaningless with 6 cases** (an AUC from 6 cases swings by ±0.25 by chance). Option B doesn't work for NC: not enough exclusions in the 2019-2021 window.
- Open question: why 44 prescribers matched to exclusions from before 2019 still show 2+ years of Part D prescribing in 2019-2021. Could be false name matches, or prescribers who were excluded but whose prescriptions still appear. Not investigated.

### Option C: one pre-specified improved model ("Isolation Forest v2"), tested once
**Written down before building or testing it.** Since the tuning set was too small (6), we are not comparing many variants. We pick one version for reasons decided in advance, test it once on the 22 test-set exclusions, and report both the original (v1) and v2 whatever the result.

**v2 changes (and why, decided before seeing v2 results):**
1. **Only count "too high."** Every feature's z-score is floored at 0 before modeling. Being unusually *low* (fewer opioids, lower cost, a drop in volume or opioid use) isn't a fraud signal, but Isolation Forest treats low and high outliers the same, which adds noise.
2. **Drop antibiotic rate.** Flagged as questionable during feature design (care quality, not fraud), drove about a third of v1 flags (mostly Family Practice, likely urgent care), and the no-antibiotics check showed it adds no validation signal (0.633 vs 0.628).
3. **Add "other drug" share** (`Othr_Tot_Clms` / `Tot_Clms`, same hidden-count handling and patient-mix adjustment as the other features). CMS's "other" category is drugs that aren't classified as brand or generic, which can include compounded drugs, a known Part D fraud concern. Hidden values: shown = keep; hidden = total − generic − brand (exact when brand is known, since brand + generic + other = total).
4. **Everything else identical to v1:** same features otherwise, 500 trees, max_samples 256, random_state 42, top 1% flagged.

**Expectation (stated in advance):** v2 AUC on the test set higher than v1 (0.633), mainly from removing "unusually low" noise. With 22 cases, a difference under about 0.1 can't be distinguished from chance.

**v1 stays reproducible:** v1 uses an explicit list of its 14 features, so adding `z_other_share` to the feature file doesn't change v1.

**v2 built (before testing):**
- `z_other_share` at the ±10 cap: 0.14%. v1 reran unchanged (315 flagged, same specialties), confirming v1 is unaffected by the new column.
- 315 flagged; **135 flagged by both v1 and v2 (43%)**.
- **Family Practice in the top 1%: 120 (v1) → 15 (v2).** Dropping antibiotics and ignoring "too low" removed most likely urgent-care flags.
- v2 flagged by specialty: Emergency Medicine 50, **Physician Assistant 38** (barely flagged in v1), Internal Medicine 26, Hospitalist 18, OB/GYN 18, Dentist 16, Family Practice 15, Cardiology 13, Psychiatry 11, Infectious Disease 9.
- v2 #1 reason: long-acting share 73, opioid rate 49, Rx per patient 34, days per Rx 32, opioid days per Rx 30, antipsychotics 24, opioid trend 20, patients on opioids 18, brand share 11, other drug share 11, cost per Rx 7, total cost 3, volume 3. **Opioid-driven: about 60% (190 of 315)**, up from 46% in v1.

**v2 final test (run once, as pre-specified):**
| | v1 (original) | v2 (pre-specified) |
|---|---|---|
| AUC (all 22) | **0.633** | 0.558 |
| p | **0.015** | 0.172 |
| AUC (fraud/drug 12) | **0.673** | 0.521 |
| Excluded in top 1% | 0 | 0 |
| Excluded in top 5% | 2 | **3** |
| Excluded in top 10% | 5 | **6** |
| Excluded in top 25% | **10** | 6 |

- **v2 did worse overall. Our prediction was wrong.** v2 slightly sharpens the very top (3 in top 5%, 6 in top 10%) but loses the middle (only 6 in top 25% vs 10), so overall AUC drops and is no longer significant.
- **Why, from the ranks:** several excluded prescribers ranked high in v1 only because of *low* values, and fell sharply in v2 once "too low" was ignored: a family practice prescriber flagged in v1 for a large volume drop (89th → 41st pct), an internal medicine prescriber with a felony controlled-substance conviction (86th → 23rd), a nurse practitioner (70th → 1st), another internal medicine prescriber (62nd → 17th).
- **Lesson: "unusually low" isn't just noise.** A sudden drop in prescribing (volume or opioids) can be a warning sign, e.g. a prescriber cutting back once an investigation, arrest, or license action begins. Our assumption that only "too high" matters was wrong for this data.
- **Decision: v1 stays the final model.** v2 is reported as a pre-specified alternative that didn't improve results. No further variants are tested on these 22 (that would be tuning on the test set). Further improvement needs more exclusions (national data).

## Step 5: Pipeline
- **Decision: run the pipeline as scheduled Databricks Jobs, not GitHub Actions.** The logic stays in the notebooks (no duplicate scripts), Databricks can already reach CMS and OIG, and Free Edition supports scheduled jobs (max 5 concurrent job tasks; compute pauses for the day if the daily quota is exceeded).
- Plan: **monthly** job downloads the newest LEIE, reruns matching/validation, and exports dashboard tables (to a Google Sheet for Tableau Public auto-refresh, if Databricks can reach Google; otherwise via CSVs in GitHub). **Yearly** feature/model rerun when CMS releases a new Part D year, run by hand.
- **Removed the outdated starter pipeline** from the repo (`src/`, `run_pipeline.py`, `config.yaml`, `scripts/`, `requirements.txt`, `data/`, `outputs/`, `.github/workflows/refresh.yml`). It predated everything built in the notebooks and failed on both scheduled runs (Oct 15, Nov 15) because of the CMS catalog format change. Still in git history if needed. README rewritten to match the current project.
- **Google access test passed:** Databricks can reach `sheets.googleapis.com` (400), `oauth2.googleapis.com/token` (404), and `www.googleapis.com` (404). Any HTTP status means reachable. So the monthly job can write dashboard tables directly to a Google Sheet, and Tableau Public can auto-refresh from it. No GitHub workaround needed.
- **Export notebook `05_export` working.** Connects to the Google Sheet as the service account (key in the private `secrets` volume, never in GitHub). First run (Nov 29, 2026): 31,360 prescribers, 22 excluded, LEIE downloaded Nov 29.
- **Sheet tabs written:** `model_results` (16 rows: AUC, p, lift at top 1/5/10/25% for Isolation Forest and LOF, all exclusions and fraud/drug convictions), `prescribers` (3,156: top 10% + every later-excluded prescriber, anonymous IDs), `specialty` (51), `area` (2), `reasons` (13), `shap` (14), `run_log` (1, grows by one row per monthly run), `about` (last updated + privacy note).
- **Privacy in the export:** no names, NPIs, cities, or ZIP codes. Specialty uses the pooled peer group (small specialties = "Other"), location is metro vs non-metro only. Anonymous IDs are assigned in shuffled order so they reveal nothing.
- Supporting saves added: SHAP importance (`03_model`) and validation results (`04_validate`) to the raw volume.
- **Databricks Job "Monthly refresh" created and tested.** Two tasks on serverless compute: `validate` (`04_validate`: downloads newest LEIE, rematches, saves validation results) → `export` (`05_export`: rebuilds and writes the Google Sheet tabs). `export` depends on `validate` with "All succeeded", so a failed validation never overwrites the sheet.
  - First manual test run (Nov 29, 2026): **both tasks succeeded**. validate 6m 34s, export 34s, 7m 9s total.
  - Gotcha: clicking "Run now" more than once queues extra runs ("maximum concurrent runs of 1"). Cancel the extras; one-at-a-time is a good safety default.
  - `02_features` and `03_model` are not in the monthly job; they only need rerunning when CMS releases a new Part D year.
- **Schedule set:** the "Monthly refresh" job runs automatically on the **25th of every month at 8:00 AM Eastern** (America/New_York). Chosen because OIG updates the exclusion list monthly and recent exclusion dates cluster around the 19th to 20th, so the 25th gives time for the new file to post.

## Step 6: Tableau dashboard
- **Live link:** https://public.tableau.com/app/profile/michelle.messer2966/viz/MedicarePartDPrescriberAnomalyDetection/Results
- **Tool: Tableau Public (Desktop Public Edition)**, built in Michelle's account. Tableau Desktop Free Edition was tried first but can't publish to the web, so we switched.
- **Data connection:** Google Drive connector to the Google Sheet the monthly job writes. To keep it auto-refreshing, the Google account is saved under Tableau Public settings > Connector Credentials, and the workbook is saved with "Keep my data in sync" checked (Tableau Public refreshes synced Google Sheets about once a day).
- **Three pages (tabs):**
  - **Results:** AUC (0.633) and p-value (0.015) tiles, plus lift at top 1/5/10/25% with a "Random = 1" line. Top 10% bar highlighted (2.27x).
  - **Why flagged:** flag rate by specialty (top 15, only specialties with 50+ prescribers so tiny groups don't jump around by chance), #1 reason each flagged prescriber was flagged (antibiotics 101, opioids 75 of 315), and metro vs non-metro flag rate (0.99% vs 1.09%, so the rural adjustment worked).
  - **Explore:** where the 22 later-excluded prescribers ranked (dots colored by exclusion type, line at the top 10% cutoff), plus a table of the top 10% + all excluded prescribers with anonymous IDs and a specialty dropdown. Note on the page: unusual does not mean wrongdoing.
- **Left off the dashboard on purpose:**
  - **LOF.** It performed much worse (AUC 0.545, not significant). It stays in the writeup as a comparison.
  - **SHAP.** It ranks features in nearly the same order as the "main reason" chart, so showing both would repeat the same point. SHAP goes in the writeup instead.
- **Design:** Arial font (Tableau's own fonts rendered as a serif font on the web), dark teal title bars, white chart cards on a light gray background, colors matching the presentation deck (teal #1A7F8E, dark teal #0F4C5C, orange #E76F51 for the main result).
- **Finding while building (limitation for the writeup):** Nurse Practitioners (5,417) and Physician Assistants (5,104) have **0 flagged** in the top 1%, even though 6 of the 22 excluded prescribers are NPs or PAs. Likely reason, not yet tested: NP and PA are not real specialties (they work across family care, psych, dermatology, and more), so their peer groups are very mixed, the robust z-scores get a wide spread, and almost no one looks unusual within the group. This matters because OIG found about a third of opioid outlier prescribers were NPs/PAs (OEI-02-20-00320).
