# Insight Studio: automated EDA in the browser

**▶ Live demo: https://abdullahalnejaimi.github.io/insight-studio/**

Drop in any CSV and get an analyst's first hour of exploratory data analysis in under a second:
trends, seasonality, correlations, segment analysis, outliers and data-quality checks,
written up as plain-English insights, each one backed by a significance test.

- **Zero dependencies.** Vanilla JavaScript, hand-written SVG charts, no frameworks, chart or stats libraries.
- **Statistically honest.** Every reported relationship carries a p-value, corrected for how many were tested.
- **Private by design.** Nothing is uploaded. All analysis runs locally in the browser.
- **Fast.** Profiles 731 rows × 11 columns in ~20 ms, and 17,000 rows in about 0.4 s.

## What it does

| Step | Technique |
|---|---|
| Type inference | Classifies each column as number, date, category, text or ID (≥90% parse rule). Row counters become IDs; 0/1 flags and small codes (1–4, 0–6) become categories; numbers that restate the date (month, year, hour) become calendar parts |
| Column profiling | Mean, median, std dev, quartiles, skewness, histogram, missing %, distinct count |
| Correlation | Pearson r for every numeric pair, interactive heatmap, t-test on r |
| Regression | Ordinary least squares with R², p-value and slope interpretation |
| Time series | Auto-picks day/week/month granularity, fills gaps, fits a linear trend (slope tested), computes YoY |
| Seasonality | Each calendar month indexed against its own year's average, kept only if it repeats across years |
| Segment analysis | Group effects (Welch's t-test vs the other rows), over-representation (share of the metric vs share of rows), mix shift over time (two-proportion z-test) |
| Multiple comparisons | Benjamini–Hochberg false-discovery-rate correction within each family of tests |
| Structure checks | Detects a column that is exactly the sum of two others, and near-duplicate columns (\|r\| ≥ 0.95), so they aren't reported as discoveries |
| Outlier detection | Tukey's far-out fences (Q3 + 3×IQR), ranked by severity rather than raw count |
| Insight engine | Turns the statistics above into ranked, plain-English findings |

The p-values come from a from-scratch Student's t distribution (regularized incomplete beta function), checked against textbook tables.

## Try it

The built-in sample is **real data**: 731 days of Capital Bikeshare rentals in Washington, DC (2011–2012) with weather,
from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)
(Fanaee-T & Gama, 2013, CC BY 4.0). Codes were turned into words and normalized weather values back into real units;
every count is unchanged. Among other things, the app finds that rentals grew 65% year over year and that a day of light
rain or snow averages 1,803 rentals against 4,504 overall.

Or drag in your own CSV.

## How it was tested

- **Raw real-world files.** The original UCI `day.csv` and `hour.csv` (17,379 rows), with coded columns, a row counter and normalized units.
  The first run picked the row counter as the main metric and reported "instant is up 200%". That led to the ID, code, calendar-part,
  sum and near-duplicate checks above.
- **A deliberately messy file.** 1,800 synthetic student records with `$8,773`-style currency, `N/A` values, gaps and planted effects.
  The top findings recover the planted effects of study hours, part-time jobs, the September enrollment spike, online-campus growth
  and the near-zero scores, and flag GPA as a near-duplicate of exam score.
- **Pure noise.** 30 rows of random numbers: the app reports that no correlation survives correction instead of reporting a fluke.

## Run it

Open `index.html` in any modern browser. That's it.
