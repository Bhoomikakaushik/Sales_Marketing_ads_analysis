# Marketing A/B Test: Did the Ad Increase Conversions?

An end-to-end analysis of a marketing A/B experiment: **ad group vs PSA (control)** on **588,101 users**. The project covers data checks and EDA, hypothesis testing with confidence intervals, a power analysis, and an interactive Tableau dashboard that turns the findings into a business recommendation.

**Live dashboard:** [Marketing A/B Testing: Ad vs PSA (Tableau Public)](https://public.tableau.com/app/profile/bhoomika.kaushik/viz/MarketingABTestingAdvsPSA/Dashboard1)

---

## Business question

> A company showed some users an ad and others a public service announcement (PSA, the control). **Did seeing the ad increase the chance that a user converted (bought)?** If so, by how much, and how sure can we be?

## Key results

| Metric | Ad group | PSA (control) |
|---|---|---|
| Users | 564,577 (96.0%) | 23,524 (4.0%) |
| Conversions | 14,423 | 420 |
| **Conversion rate** | **2.55%** | **1.79%** |

- **Absolute lift:** +0.77 percentage points (about **+43% relative**).
- **95% confidence interval for the lift:** about 0.60 to 0.94 percentage points.
- **Two-proportion z-test:** z ≈ 7.4, **p < 0.001**, so we reject the null hypothesis of equal conversion rates.
- **Odds ratio (ad vs PSA):** 1.44, 95% CI 1.31 to 1.59.
- **Chi-square test (group vs conversion):** χ² = 54.0, 1 degree of freedom, p ≈ 2 × 10⁻¹³.

**Recommendation:** The ad produces a statistically significant and practically meaningful lift in conversion, so it is worth continuing. Run a follow-up experiment on timing (for example Monday/Tuesday) before shifting budget on that basis.

## Other findings (patterns, not proven causes)

Conversion rates below combine both groups.

- **Day of week:** Monday (3.28%) and Tuesday (2.98%) convert best. Saturday (2.11%) and Thursday (2.16%) convert least. Chi-square test of day vs conversion: χ² = 410.0, 6 degrees of freedom, p < 0.001.
- **Time of day:** Evening (2.80%) and Afternoon (2.72%) beat Night (2.36%) and Morning (2.08%). Chi-square: χ² = 199.1, 3 degrees of freedom, p < 0.001.
- **Ad exposure:** `total ads` is heavily right-skewed (median 13, mean 24.8, maximum 2,065), so heavy users are a small share of the data. See the dashboard for conversion by exposure bucket.

With about 588,000 users, almost any difference is "statistically significant", so the size of the effect matters more than the p-value. That is why this project reports rates, lifts and confidence intervals.

## Dataset

Kaggle **Marketing A/B Testing** dataset (`marketing_AB.csv`): [add the Kaggle link here].

| Column | Meaning |
|---|---|
| `user id` | Unique user identifier |
| `test group` | `ad` (saw the ad) or `psa` (saw a public service announcement, the control) |
| `converted` | Whether the user purchased (True/False) |
| `total ads` | Number of ads the user saw |
| `most ads day` | Day of the week the user saw the most ads |
| `most ads hour` | Hour of the day (0 to 23) the user saw the most ads |

The raw CSV is not included in this repository. Download it from Kaggle and place it next to the notebook.

## Methodology

1. **Data checks:** shape, types, missing values (none found), frequency tables and summary statistics, including skewness and kurtosis for continuous variables.
2. **EDA:** distributions of `total ads` and `most ads hour`, an IQR outlier check on `total ads` (heavy users kept, since they are real people), conversion by day, hour and time-of-day slot.
3. **Association tests:** chi-square tests of independence with expected-count checks and residuals, and an odds ratio with a 95% confidence interval for ad vs PSA.
4. **Power analysis:** sample size per group needed for 80% power at α = 0.05 (5,631 per group for the observed effect).
5. **A/B test:** two-proportion z-test on the full data, a 95% confidence interval for the difference, and absolute and relative lift.
6. **SQL:** the same questions answered with SQL queries (grouping, CTEs, self-join) on SQLite. <!-- Delete this line if you did not add the SQL section to the notebook. -->
7. **Dashboard:** four Tableau Public views (by group, day, hour and ad exposure) with confidence intervals and a written recommendation.

## Dashboard

The Tableau dashboard contains:

- **By group:** ad vs PSA conversion rate with labels.
- **By day:** conversion for each group, Monday to Sunday.
- **By hour:** conversion by hour of day for each group.
- **By ads seen:** conversion by number of ads seen, bucketed (1, 2-5, 6-10, 11-25, 26-50, 51-100, 101-250, 250+).

Aggregated tables for Tableau are exported by the notebook into a `tableau_data/` folder (`by_group.csv`, `by_day.csv`, `by_hour.csv`, `by_ads.csv`). Each has users, conversions, conversion rate and a 95% confidence interval.

*(Add a screenshot of the dashboard here: `![Dashboard](images/dashboard.png)`.)*

## Repository structure

```
.
├── <your_notebook_name>.ipynb   # EDA, statistical tests, A/B test, Tableau export
├── tableau_data/                # Aggregated CSVs used by the Tableau dashboard
├── images/                      # Dashboard screenshot
└── README.md
```

*(Adjust the names to match your repository.)*

## How to run

1. Clone the repository and download `marketing_AB.csv` from Kaggle into the project folder.
2. Install the dependencies:
   ```bash
   pip install pandas numpy scipy statsmodels matplotlib seaborn jupyter
   ```
3. Open the notebook and choose **Restart & Run All**. It creates the `tableau_data/` folder.
4. To rebuild the dashboard, open Tableau Public, connect to the CSV files in `tableau_data/`, and create a calculated field `SUM([Conversions]) / SUM([Users])` for the conversion rate.

## Tech stack

- **Python:** Pandas, NumPy, SciPy, statsmodels, Matplotlib, Seaborn
- **SQL:** SQLite
- **Visualisation:** Tableau Public
- **Environment:** Jupyter Notebook

## Limitations

- **Imbalanced groups (96% / 4%).** The z-test handles this, but the PSA estimate is less precise, so its confidence interval is wider.
- **Observational patterns by day, hour and exposure are correlations.** They do not show that changing the day or time would change conversion.
- **No randomisation check is possible.** The dataset does not say how users were assigned, so the analysis assumes the assignment was random.
- **The power calculation uses the observed effect.** It is shown as a sample-size illustration, not as a pre-experiment plan.
- **No revenue data.** Conversion is a yes/no outcome, so this analysis cannot estimate profit or return on ad spend.

## Next steps

- Check the lift within segments (day, time slot, exposure level) with proper multiple-comparison control.
- Fit a logistic regression to estimate the ad effect while adjusting for exposure, day and hour.
- Explore uplift modelling to see which users respond most to the ad.

## Author

**Bhoomika Kaushik**: Integrated M.Tech (IT), IIPS, DAVV Indore
[GitHub](https://github.com/Bhoomikakaushik) · [LinkedIn](https://linkedin.com/in/bhoomika-kaushik) · [Portfolio](https://bhoomikakaushik.github.io/portfolio/)
