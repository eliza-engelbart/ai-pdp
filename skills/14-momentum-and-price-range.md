# Skill 14: Momentum and Price Range

## Purpose
Match the offer to demand that is already moving, and derive an evidence-based price range (low / likely / high) from patterns in what people already pay. The output is a hypothesis range to test, never a quote.

## Use when
Stage 1 (alongside market research), Stage 2 (to select and time the offer), Stage 4 (as the price input to the economics). Feeds [12-hypotheses-and-experiments.md](12-hypotheses-and-experiments.md) and [06-model-economics.md](06-model-economics.md).

## Part A: Momentum

1. **Collect trend signals** for the problem and buyer, with source and access date:
   - Search interest over time (for example Google Trends): direction, seasonality, breakouts.
   - Marketplace velocity: new listings per month, review dates and counts on comparable items, bestseller or rank signals where shown.
   - Community activity: questions, complaints and requests in forums and groups, with frequency and recency.
   - External drivers: calendar events, deadlines, regulation changes, seasons, cultural moments, platform changes.
   - Supply side: competitor count rising or falling, price drift over time.
2. **Classify each signal:** rising, flat, falling, or seasonal. Note the window it covers.
3. **Timeliness.** Estimate the window: when demand starts, peaks and fades, and the time needed to build and test. If build time plus test time exceeds the window, say so, shrink the offer, or pick another.
4. **Score momentum** from 0 to 3 per signal type (0 = none or falling, 3 = strong and rising). Report the sum and the weakest signal. Do not average away a falling core signal.
5. **Pattern check.** Does the demand repeat (yearly, monthly) or is it a one-off spike? Repeating patterns support recurring products.
6. **Label evidence quality:** A (direct, recent, item-level), B (indirect or older), C (anecdotal). Never present C as A.

## Part B: Price range

1. **Gather observed prices** from the research table: comparable listings, adjacent substitutes, bundles, and the free alternative (price zero, with what it lacks).
2. **Describe the distribution:** minimum, 25th percentile, median, 75th percentile, maximum, and sample size. If fewer than about 8 comparables, say the range is rough.
3. **Weight by evidence.** Give more weight to items with item-level purchase indicators (grade A) than to listings with none.
4. **Adjust for our position:** scope relative to comparables (pages, depth, extras), differentiation, brand, audience. Justify each adjustment in one line. Per-unit price relative to scope (price per page, per use, per month) helps compare.
5. **Check the price ladder:** entry tier, core offer, bundle or premium. Note where buyers commonly cluster.
6. **Willingness-to-pay probes (when buyers are reachable).** Ask four questions in a fixed script: at what price is it too cheap to trust, a bargain, getting expensive, too expensive. Mark the range where the answers overlap (Van Westendorp). Keep notes of sample size. Small samples give direction only.
7. **Output the range:**
   - **Low** (penetration price, floor from the cheap cluster or from the economics break-even)
   - **Likely** (median adjusted for scope)
   - **High** (premium cluster, only if differentiated)
   Each with the evidence grade and the reasoning.
8. **Sanity check against the economics:** at each price, net per order and break-even CPC from [06-model-economics.md](06-model-economics.md). If the lowest price in the range is below the viable floor, the offer needs a higher price, lower costs, or a different channel.
9. **Turn it into hypotheses:** for example, "at the likely price, at least X% of qualified visitors convert." Register with a refute threshold.

## Templates

**Momentum table**

| Signal | Source and date | Direction (rising / flat / falling / seasonal) | Window | Score 0-3 | Evidence grade |
|--------|-----------------|-----------------------------------------------|--------|-----------|----------------|

**Price range card**

```
Observed prices: n=__, min __, p25 __, median __, p75 __, max __
Free alternative and what it lacks:
Adjustments (scope, differentiation, audience) and reasons:
Range:  low $__  likely $__  high $__
Evidence grade per point:
Viable floor from economics: $__
Willingness-to-pay probe: n=__, acceptable range $__ to $__ (or not run)
Timing window: starts __, peaks __, ends __, build + test time __
Hypothesis to test:
```

## Output
Momentum table with a score, timing window, price range card, hypotheses added to the registry.

## Exit check
- [ ] Each trend signal sourced, dated and graded
- [ ] Timing window compared with build and test time
- [ ] Price range derived from observed prices with sample size stated
- [ ] Adjustments justified, free alternative considered
- [ ] Range checked against the viable floor
- [ ] Range stated as a hypothesis, not a forecast

## Stop and ask
Contacting prospective buyers for price probes, posting in communities, or using any paid data source.
