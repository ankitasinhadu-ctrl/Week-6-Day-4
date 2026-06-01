# Reflection

## What surprised me about the results

The biggest surprise was the contrast between two tests run on the same data.
The CPA t-tests found **zero** significant differences across 15 channel pairs,
while Fisher's exact test on conversion rates flagged **9 of 15** as significant.
At first that looked contradictory — how can the channels be identical on one
metric and "different" on another? The answer was sample size. The t-tests
worked on ~33,000 noisy per-campaign CPA values, where a 1% gap drowns in the
variance. Fisher's test pooled ~18 million clicks per channel and treated each
as an independent trial, which gave it enough sensitivity to detect conversion-
rate differences of 0.05 percentage points — differences that mean nothing in
practice. Seeing "statistically significant but practically meaningless" as a
concrete number, rather than a textbook phrase, was the moment the concept
clicked.

I was also surprised by how dangerous a mechanical recommendation can be. The
"allocate proportional to composite rank" method produced a 2.5× spread in
budget (~$49K to ~$123K per channel) built entirely on ranking differences I had
already shown were noise. It was a vivid reminder that a sound-looking procedure
can manufacture a confident, expensive, and wrong decision.

## How multiple-comparisons correction changed my conclusions

For CPA, correction changed nothing — there was no signal to begin with. For
conversion rate, it trimmed the 9 raw "significant" results to 7 under Bonferroni
while FDR kept all 9, which made the difference between the two methods tangible:
Bonferroni guards against making even one false claim and so discards borderline
results, whereas FDR tolerates a controlled fraction of false positives in
exchange for more power. More importantly, correction reframed how I read the
findings. Even the results that survived every correction had odds ratios of
~1.00, so correction confirmed a few differences were *real* without making them
*useful*. The lesson: correction controls false positives; it does not rescue
you from the separate problem of trivial effect sizes.

## Limitations of this analysis

- The dataset appears synthetic and uniformly distributed, so the channel
  equivalence may partly reflect how the data was generated rather than a
  real-world finding.
- Conversion counts and revenue were derived from a rate and an ROI figure, not
  measured directly, so they carry modeling assumptions.
- Treating each click as an independent observation overstates statistical
  evidence; the campaign is arguably the more honest unit of analysis.
- The power analysis relies on a simulation with assumed normality and a fixed
  coefficient of variation, which may not match real daily CPA behavior.

## How I would communicate this to non-technical stakeholders

I would lead with the decision, not the statistics: "The six channels perform
the same on cost and conversion, so we should keep spend roughly equal and not
chase small differences." To make it intuitive, I would show the conversion-rate
bar chart on a true zero-based scale — the bars are visibly identical — and the
overlapping confidence intervals, which communicate "we can't tell these apart"
without a single p-value. I would explicitly warn against the proportional
allocation, framing it as "this would move six figures based on differences too
small to trust," and close by recommending a controlled test as the only sound
basis for any future reallocation.
