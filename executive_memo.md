## Marketing Channel Performance Analysis — Executive Memo

**To:** Chief Marketing Officer
**From:** Ankita Sinha, Marketing Analyst
**Date:** May 2026
**Re:** Statistical evaluation of channel performance and $500K monthly budget allocation
**Dataset:** Kaggle "Marketing Campaign Performance Dataset" (Manisha Bhatt) — 200,000 campaigns across 6 channels, Jan–Dec 2021
**Period analyzed:** Full calendar year 2021

---

## Executive Summary

We evaluated six marketing channels — Email, Facebook, Google Ads, Instagram, Website, and YouTube — to determine whether their performance differs enough to justify reallocating the $500K monthly budget. Using a rigorous, multi-test approach (t-tests, Fisher's exact tests, multiple-comparisons correction, effect sizes, and power analysis), **the evidence indicates the six channels perform equivalently on the metrics that drive budget decisions.** Where statistically significant differences appear, they are far too small to have any business meaning.

Our recommendation is to **maintain a roughly equal budget allocation** and to treat any future reallocation as a decision that must be earned through a controlled, adequately powered experiment — not inferred from the small differences visible in historical data.

---

## Key Findings

### 1. No channel demonstrates a meaningful advantage
On blended (pooled) metrics, the six channels cluster tightly: cost per acquisition (CPA) spans roughly $282–$285, return on ad spend (ROAS) sits at ~5.0 for every channel, and conversion rate is ~8.0% across the board. Website and Facebook rank marginally highest on a composite score, but the gaps separating them from the rest fall within statistical noise (see Caveats).

### 2. Statistically significant differences are not practically significant
- **CPA:** None of the 15 pairwise comparisons were statistically significant (0/15), and every effect size was negligible (Cohen's d < 0.02). Bootstrap 95% confidence intervals for channel CPA overlap completely.
- **Conversion rate:** 9 of 15 comparisons were statistically significant before correction; 7 survived the strict Bonferroni correction and 9 survived the Benjamini–Hochberg (FDR) correction. **However, every one of these "significant" differences is 0.06 percentage points or smaller, with odds ratios essentially equal to 1.00.** They reach significance only because each channel pools ~18 million clicks, giving the test enormous sensitivity to trivial differences.

### 3. Data adequacy (power analysis)
A simulation-based power analysis shows that with a standard ~90-day test window we can reliably (80% power) detect CPA differences of **10% or larger**. Detecting a **5%** difference would require roughly **140 days** of data. The differences actually observed between channels (~1–2%) are smaller than what can be reliably detected and smaller than what would matter commercially.

---

## Recommendations

1. **Maintain near-equal allocation (~$83,300 per channel).** No channel shows evidence of superior efficiency, so there is no data-driven basis for favoring one over another.
2. **Do not adopt a "proportional to ranking" allocation.** A mechanical composite-score allocation would swing spend from ~$49K to ~$123K per channel — a 2.5× spread built entirely on differences our tests show are noise. This is precisely the kind of false-positive-driven mistake to avoid.
3. **Earn reallocations through controlled experiments.** Before shifting budget, run an adequately powered A/B or geo test. Our power analysis indicates ~40 days suffices to detect a 10% effect, while smaller targets require materially longer.
4. **Look beyond the metrics in this dataset.** Because the channels are statistically indistinguishable here, allocation decisions should be informed by factors not captured in the data — strategic fit, audience reach, creative quality, and incrementality.

---

## Statistical Caveats

- **Data source and nature:** This is a public Kaggle dataset whose values appear synthetically generated and uniformly distributed; observed channel equivalence may partly reflect how the data was created, and findings should not be extrapolated to real campaigns without validation.
- **Derived metrics:** Conversion counts were reconstructed as `Clicks × Conversion_Rate` (rounded), and revenue was derived as `Cost × ROI` because the dataset contains no raw revenue column. These are documented modeling assumptions, not measured values.
- **Multiple comparisons:** Both Bonferroni and FDR corrections were applied. We report corrected results to avoid overstating the number of real differences.
- **Statistical vs. practical significance:** Several conversion-rate results are statistically significant yet practically meaningless. Significance was driven by very large sample sizes, not by large effects.
- **Unit of analysis:** Fisher's exact tests treated each of the ~18M clicks as an independent trial. This inflates statistical significance; the more conservative experimental unit is the campaign. The tiny p-values should be read in that light.
- **Confidence intervals:** Channel CPA confidence intervals overlap entirely, reinforcing that the channels cannot be reliably distinguished.
- **External factors:** Seasonality, creative changes, audience targeting, and market conditions are not controlled for and could affect real-world performance.
- **Power analysis limitations:** Power estimates come from a Monte Carlo simulation assuming normally distributed daily CPA with a fixed 15% coefficient of variation; real data may differ.

---

## Next Steps

1. Adopt the equal-allocation baseline for the upcoming budget cycle.
2. Identify one or two channels to test against each other in a controlled experiment, sized for at least 80% power on a 10% effect (~40+ days).
3. Instrument true conversion and revenue tracking so future analyses rely on measured rather than derived values.
4. Revisit allocation after the first experiment concludes, using corrected, effect-size-aware results.

*Prepared as part of the statistical analysis lab. All code, data, and figures are available in the accompanying repository.*
 Marketing Channel Performance Analysis � Executive Memo
(paste the full memo text here) ...
