# Statistical Analysis Lab — Marketing Channel Performance

Statistical evaluation of 6 marketing channels to inform a $500K monthly budget
allocation. The analysis applies hypothesis testing, effect sizes, multiple-
comparisons correction, and power analysis, then translates the results into a
business recommendation.

**Headline result:** the six channels are statistically equivalent on the
metrics that matter; the few "significant" conversion-rate differences are too
small to be practically meaningful. Recommendation: keep allocation near-equal
and run controlled experiments before any material reallocation.

## Dataset

- **Name:** Marketing Campaign Performance Dataset (Manisha Bhatt)
- **Source:** Kaggle — https://www.kaggle.com/datasets/manishabhatt22/marketing-campaign-performance-dataset
- **Size:** 200,000 campaigns, 6 channels, full-year 2021
- **Why chosen:** balanced groups (~33K rows each), the raw counts needed for
  Fisher's test, cost/ROI for CPA and ROAS, and a date column for power analysis.

## File map

| File | What it is |
| --- | --- |
| `data_exploration.ipynb` | Part 1 — loads and cleans the raw CSV, derives metrics, builds the summary table and exploratory charts |
| `marketing_data.csv` | Cleaned dataset produced by Part 1 (input for the statistics notebook) |
| `statistical_analysis.ipynb` | Parts 2–4 — t-tests, Fisher's exact tests, Bonferroni & FDR correction, and power analysis |
| `cpa_comparison_results.csv` | Pairwise CPA t-test results with correction columns |
| `conversion_rate_comparison_results.csv` | Pairwise conversion-rate Fisher results with correction columns |
| `executive_memo.md` | Part 5 — business recommendations and caveats |
| `reflection.md` | Reflection on the analysis and what it revealed |
| `group_metrics_overview.png` | Channel comparison across six metrics |
| `group_distributions.png` | Within-channel distributions (box plots + histograms) |
| `metric_comparison_heatmap.png` | Heatmap of CPA pairwise p-values |
| `rate_comparison.png` | Conversion rate by channel |
| `correction_comparison.png` | Significant counts under each correction method |
| `power_analysis_cpa.png` | Power curves by effect size and sample size |

## How to run

1. Place the raw `marketing_campaign_dataset.csv` (from Kaggle) in this folder.
2. Run `data_exploration.ipynb` top to bottom — it produces `marketing_data.csv`
   and the Part 1 charts.
3. Run `statistical_analysis.ipynb` top to bottom — it reads `marketing_data.csv`
   and produces the remaining results, charts, and CSVs.

**Requirements:** Python 3.10+, with `numpy`, `pandas`, `scipy` (1.11+ for
`false_discovery_control`), `matplotlib`, and `seaborn`.

## Key assumptions

- Conversion counts were derived as `Clicks × Conversion_Rate` (rounded), since
  the dataset provides a rate but not a raw count.
- Revenue was derived as `Cost × ROI` (no revenue column exists), so ROAS equals
  ROI by construction.

Narrative findings live in `executive_memo.md`; this README is only a map.
