# Insight Studio: automated EDA in the browser

**▶ Live demo: https://abdullahalnejaimi.github.io/insight-studio/**

Drop in any CSV and get an analyst's first hour of exploratory data analysis in under a second:
trends, seasonality, correlations, segment analysis, outliers and data-quality checks,
written up as plain-English insights.

- **Zero dependencies.** Vanilla JavaScript, hand-written SVG charts, no frameworks or chart libraries.
- **Private by design.** Nothing is uploaded. All analysis runs locally in the browser.
- **Fast.** Profiles ~3,000 rows × 12 columns in ~25 ms.

## What it does

| Step | Technique |
|---|---|
| Type inference | Samples each column and classifies it as number, date, category, text or ID (≥90% parse rule) |
| Column profiling | Mean, median, std dev, quartiles, skewness, histogram, missing %, distinct count |
| Outlier detection | Tukey's far-out fences (Q3 + 3×IQR), ranked by severity rather than raw count |
| Correlation | Pearson r for every numeric pair, shown as an interactive heatmap |
| Regression | Ordinary least squares with R², slope interpretation, scatter plot |
| Time series | Auto-picks day/week/month granularity, fills gaps, fits a linear trend, computes YoY |
| Seasonality | Each calendar month indexed against its own year's average, kept only if it repeats across years |
| Segment analysis | Mix shift over time, concentration (share vs equal share), and group-mean effect sizes in standard deviations |
| Insight engine | Turns the statistics above into ranked, plain-English findings |

## Run it

Open `index.html` in any modern browser. That's it.

## Try it

Click **Sample data** for a synthetic 2-year e-commerce dataset with real patterns built in
(growth, December seasonality, a channel shift to mobile, delivery time hurting ratings, bulk-order outliers),
or drag in your own CSV.
