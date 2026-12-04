# Does Higher Education Still Pay Off?

**Degree wage premiums for 25–29 year-olds in the United Kingdom, 2014–2016 to 2022–2024**

![Degree wage premium over time](images/02-degree-wage-premium.png)

Between 2014–2016 and 2022–2024 the share of UK 25–29 year-olds holding a degree rose by
12.1 percentage points, while the hourly wage premium earned by graduates fell — by
25.6 points for a first degree and 39.5 points for a higher degree. This project asks
whether those two trends are two sides of the same story, and shows that the data are
consistent with that reading but cannot prove it.

**Status:** completed (course project, December 2025). **Authors:** HUANG HAO, LI JIAMAN.

---

## Research question

> Among young adults in the United Kingdom, has the hourly wage premium for degree holders
> narrowed as the share of young people with a degree has increased?

Two sub-questions structure the analysis:

1. How did the degree premium change across the nine rolling three-year periods from
   2014–2016 to 2022–2024?
2. Is a higher degree-attainment rate associated with a smaller premium, once the two
   degree levels are examined separately?

## Data

| File | Rows × cols | Content |
| --- | --- | --- |
| `datasets/IN35-3.0-income-returns-to-education--full-dataset.csv` | 112 × 21 | Adjusted hourly earnings by highest qualification, UK, rolling three-year periods 2014–2016 to 2022–2024, plus the official 2022–2024 percentage differences |
| `datasets/IN23-3.0-highest-qualification--full-dataset.csv` | 541 × 21 | Share of the population whose highest qualification is a first degree or a higher degree, UK, by socio-economic background |

- **Publisher:** Social Mobility Commission, *State of the Nation* — Social Mobility Data Explorer (GOV.UK).
- **Underlying survey:** Office for National Statistics, Labour Force Survey (LFS), weighted using LFS income weights.
- **Source pages:**
  - Income returns to education: <https://social-mobility.data.gov.uk/state-of-the-nation/intermediate_outcomes/work_in_early_adulthood_%2825_to_29_years%29/income_returns_to_education/3.0>
  - Highest qualification: <https://social-mobility.data.gov.uk/state-of-the-nation/intermediate_outcomes/routes_into_work_%2816_to_29_years%29/highest_qualification/latest>
- **Licence and permissions:** all content on the Social Mobility Data Explorer is published under the
  [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/),
  except where otherwise stated. The licence permits copying, publishing, distribution and
  adaptation, including for commercial use, provided the source is acknowledged. The two CSV
  files are redistributed here unmodified for reproducibility, with that attribution. The data
  contain no personal or sensitive information: every value is an aggregate estimate.
- **Population and period:** UK, people aged 25–29, nine rolling three-year periods ending
  2016, 2017, … 2024. `year` in the analysis is the *end* year of the window, so `year = 2016`
  means 2014–2016 and `year = 2024` means 2022–2024. Consecutive windows share two years.

### Two properties of the data that shape the interpretation

1. **The earnings series is a modelled estimate, not a raw average wage.** Values are hourly
   earnings at 2024 prices, adjusted for inflation and controlling for socio-economic
   background, sex and age. The reference person behind the published estimates is a
   27-year-old man from a lower working-class background, so the levels are not the average
   pay of all young adults. Relative comparisons between qualification levels remain the
   meaningful quantity.
2. **Attainment is measured for the whole age group, not for the regression's reference
   group.** The attainment series uses the `Total` socio-economic background category, because
   a background-specific denominator for the same reference person is not published at this
   level of detail.

## Methods and tools

Python 3 with `pandas` (cleaning, reshaping, merging), `matplotlib` and `seaborn`
(visualisation), and `scikit-learn` (`LinearRegression`, `train_test_split`, RMSE). No
inferential or causal-identification library is used; the regressions are descriptive.

1. **Cleaning.** Column names and categorical values are stripped of whitespace; the `value`
   column is coerced to numeric. Missing values in the columns actually used by the analysis
   are filled with the mean of that column, and the count filled is reported in the notebook.
   No rows are dropped.
2. **Earnings trend.** Rows are filtered to `chart_type == 'trend'`, `area_name == 'United
   Kingdom'`, excluding the `Total` category, which is not a qualification level. This yields
   9 periods × 6 qualification levels.
3. **Wage premium.** For each period the lowest qualification (`Lower level (below CSE grade
   1)`) is the baseline:

   `premium_pct = (hourly_earnings / baseline_earnings − 1) × 100`

   The premium is computed for all levels but analysed for `First degree` and
   `Higher degree`. As an external check, the 2024 values are compared with the
   `edu_percentage` rows published by the same source for 2022–2024; they agree to three
   decimal places.
4. **Attainment.** Rows are filtered to `chart_type == 'trend_moving_average'`,
   `area_name == 'United Kingdom'`, `secondary_split_value == 'Total'` and the `first` /
   `higher` categories, then pivoted to one row per period. The two categories are summed to
   give `degree_or_higher_pct`.
5. **Merge.** The two degree series (18 rows) are left-joined to attainment on
   `year` + `time_period`; the join is validated as many-to-one.
6. **Exploratory analysis.** Four figures: adjusted earnings by qualification; premium over
   time; attainment over time; attainment against premium, with a fitted line per degree
   level (no confidence band, because the rolling windows are not independent observations).
7. **Modelling.** Ordinary least squares via `sklearn.linear_model.LinearRegression`, fitted
   separately for each degree level: premium on year (trend) and premium on attainment
   (association). Models are evaluated with a 70/30 train–test split (`random_state=1`) using
   test R² and RMSE in percentage points, and inspected through a residual plot.

## Key findings

### 1. Attainment rose sharply

The share of 25–29 year-olds with at least a first degree rose from **40.2%** in 2014–2016
to **52.4%** in 2022–2024 (+12.1 percentage points). First degrees contributed 29.3 → 35.2
points and higher degrees 10.9 → 17.2 points.

![Degree attainment over time](images/03-degree-attainment.png)

### 2. The premium fell, unevenly

| Period | First degree | Higher degree |
| --- | --- | --- |
| 2014–2016 | 52.85% | 80.94% |
| 2019–2021 (plateau) | 55.32% | 63.73% |
| 2022–2024 | 27.22% | 41.41% |
| **Change, 2016 → 2024** | **−25.63 pp** | **−39.54 pp** |

The decline is not monotonic: the first-degree premium held between 45% and 55% from
2014–2016 all the way to 2019–2021, then fell by 28 points in three periods. This matters —
a single straight line through nine points hides a long plateau and a sharp break.

![Adjusted hourly earnings by qualification](images/01-earnings-by-education.png)

### 3. Higher attainment goes with a smaller premium

Fitted separately for each degree level over the nine periods:

| Model | Slope | R² |
| --- | --- | --- |
| First degree premium on year | −2.09 pp per year | 0.39 |
| Higher degree premium on year | −3.94 pp per year | 0.77 |
| First degree premium on attainment | −1.06 pp per attainment pp | 0.32 |
| Higher degree premium on attainment | −2.06 pp per attainment pp | 0.65 |

![Attainment against premium](images/04-attainment-vs-premium.png)

The association is negative for both degree levels and stronger for higher degrees, which is
what a "more graduates, less scarcity value" story predicts. The first-degree relationship is
weak (R² ≈ 0.32) and visibly bends: the premium stays between 45% and 55% while attainment
rises from 40% to 49%, then collapses once attainment passes 49%. A straight line is a poor
description of that shape.

### 4. Out-of-sample performance is poor, and that is informative

With a 70/30 split (6 training points, 3 test points): first degree test R² = **−0.47**,
RMSE = 11.1 pp; higher degree test R² = **0.01**, RMSE = 8.7 pp. The negative R² means the
fitted line predicts held-out periods worse than their mean. Splitting nine serially
overlapping windows at random also leaks information: a test period shares two of its three
years with a neighbouring training period.

![Residuals of the attainment models](images/05-model-residuals.png)

Residuals are not randomly scattered — the 2022–2024 points sit well below the line for both
degree levels, and the first-degree residuals trace an arch. The recent fall is larger than
the historical attainment–premium relationship would predict, which suggests something other
than attainment — post-pandemic pay dynamics, compositional change in the graduate workforce,
or a change in the underlying survey measurement — is involved.

## Limitations

1. **Nine overlapping windows are not nine independent observations.** Adjacent periods share
   two-thirds of their years, so autocorrelation is built into the design, the effective
   sample is far smaller than 9, and random train–test splitting is optimistic. R² values and
   test errors should be read as descriptive, not as evidence of predictive skill.
2. **The premium is a model quantity for a specific reference person.** It compares adjusted
   hourly earnings of a 27-year-old man from a lower working-class background, not the average
   graduate against the average non-graduate. Conclusions about "graduates" in general are
   therefore not licensed by these numbers.
3. **Attainment and earnings use different socio-economic background definitions.** Attainment
   is `Total` background; earnings are conditioned on background. The two series are related
   but not perfectly matched.
4. **Association, not causation.** The negative slopes are consistent with credential
   inflation, but also with cohort composition, the post-2021 labour market, or the 2024
   methodology and inflation-base change that the publisher warns makes this year's estimates
   non-comparable with 2024's release. No identification strategy is used here.
5. **The premium is not a return on investment.** Tuition fees, maintenance costs, three or
   more years out of the labour market, and non-wage returns are all outside the data.
6. **Mean imputation was applied** to the few missing values in the analysis columns. No
   column used here had substantial missingness, but imputation shrinks variance and was not
   sensitivity-tested.
7. **Small sample, simple models.** With nine points per group, adding predictors or
   non-linear terms would overfit and cannot be validated; the models were deliberately kept
   to one variable each.

## Reproducing the analysis

Requirements: Python 3.9 or newer (tested on Python 3.9 with the package versions listed in
`requirements.txt`).

```bash
# 1. Get the code and data
git clone https://github.com/USERNAME/data-science-project.git
cd data-science-project

# 2. Install dependencies (a virtual environment is recommended)
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 3. Run the notebook top to bottom
jupyter notebook analysis.ipynb
#   or, non-interactively:
jupyter nbconvert --to notebook --execute --inplace analysis.ipynb
```

The notebook expects `datasets/` to sit next to it (it reads `./datasets/...`), so run it from
the repository root. Execution takes about 10 seconds and rewrites the five PNG files in
`images/`. The figure order is `01` earnings, `02` premium, `03` attainment, `04` attainment
vs premium, `05` residuals.

Values that should reappear, as a quick check that the pipeline ran correctly:

| Check | Expected |
| --- | --- |
| Rows in the merged analysis frame | 18 |
| Duplicate `year` × `education` rows | 0 |
| Attainment, 2014–2016 → 2022–2024 | 40.249% → 52.380% |
| First-degree premium, 2014–2016 → 2022–2024 | 52.85% → 27.22% |
| Higher-degree premium, 2014–2016 → 2022–2024 | 80.94% → 41.41% |
| 2024 premium vs published `edu_percentage` | difference 0.000 pp |
| First-degree test R² / RMSE | −0.472 / 11.12 pp |

## Repository structure

```
data-science-project/
├── analysis.ipynb                  # full analysis: import → clean → EDA → model → evaluate
├── README.md                       # this file
├── requirements.txt                # pinned Python dependencies
├── datasets/
│   ├── IN35-3.0-income-returns-to-education--full-dataset.csv
│   └── IN23-3.0-highest-qualification--full-dataset.csv
└── images/
    ├── 01-earnings-by-education.png
    ├── 02-degree-wage-premium.png
    ├── 03-degree-attainment.png
    ├── 04-attainment-vs-premium.png
    └── 05-model-residuals.png
```

## Column reference (the fields actually used)

| Field | Meaning |
| --- | --- |
| `chart_type` | Which published chart the row belongs to: `trend` (earnings over time), `edu_percentage` (2022–2024 percentage differences), `trend_moving_average` (qualification shares) |
| `area_name` | Geography; the analysis keeps `United Kingdom` |
| `primary_split_value` | Period end year (`2016`…`2024`) or qualification level, depending on `chart_type` |
| `secondary_split_value` | Qualification level (earnings file) or socio-economic background (qualification file) |
| `tertiary_split_value` | `first` / `higher` qualification categories in the qualification file |
| `time_period` | Human-readable window, e.g. `2022 to 2024` |
| `value` | The measure itself — £ per hour for `trend`, percentage otherwise |
| `lci`, `uci` | 95% confidence limits (present for most rows, not used in this analysis) |
| `sample_size` | LFS sample size behind the estimate, where published |

---

*Data: Social Mobility Commission, State of the Nation 2026, Social Mobility Data Explorer,
contains public sector information licensed under the Open Government Licence v3.0.
Underlying survey: ONS Labour Force Survey.*
