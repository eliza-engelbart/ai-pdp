# Skill 13: Metrics, Instrumentation and Sensitivity

## Purpose
Decide what to measure, make sure the measurement is trustworthy, and find which assumptions the economics depend on most.

## Use when
Before any test (set up measurement), during Stage 4 (sensitivity), and in Stage 6 (reading data).

## Steps
### A. Define the funnel
1. List the stages: impression, click, page view, checkout start, order, delivery, refund, repeat or referral.
2. For each, define the metric precisely: numerator, denominator, window, source. Example: "click-to-order conversion = orders / unique clicks in 14 days."
3. Pick one **primary metric** per test. Others are diagnostics.

### B. Instrument
1. Tag each channel and test with a distinct label (UTM parameters on links) so results attribute correctly.
2. Record the data source for each number: platform dashboard, export, manual count. Note the date pulled.
3. Log in the scorecard at fixed intervals. Never backfill from memory.
4. Keep raw exports in the working folder, unedited.

### C. Data quality checks
- Exclude owner, tester and friend traffic and orders, or flag them.
- Check for double counting, bot traffic and refunds netted against orders.
- Reconcile: platform orders vs payout vs scorecard.
- Note changes mid-test (price, page, channel). Any change restarts the experiment.

### D. Unit economics as a model
1. Contribution margin per order = price minus percentage fees, fixed fees, other variable costs, expected refunds.
2. Break-even CPC = contribution margin x click-to-order conversion.
3. Payback: orders needed to cover fixed and build costs = fixed cost / contribution margin.
4. Time cost: log hours spent. An hourly figure is often the real constraint.

### E. Sensitivity analysis
1. Vary one input at a time over a plausible range (conversion, price, fee, refund rate, CPC).
2. Rank inputs by how much they move break-even or net result (a simple tornado table).
3. The top inputs are the assumptions to test first. Feed them to [12-hypotheses-and-experiments.md](12-hypotheses-and-experiments.md).
4. Run best, base and worst cases. If the worst case loses more than the approved budget, redesign the test.

### F. Reading results
- Report the observed count, the denominator and an interval, not only a percentage.
- Compare against the pre-registered threshold and the model assumption.
- Update the model with measured values and relabel them "measured" with date and sample size.

## Sensitivity table template

| Input | Low | Base | High | Net per order at low | at base | at high | Swing |
|-------|-----|------|------|----------------------|---------|---------|-------|

## Measurement plan template

```
Test ID:
Primary metric (definition):
Diagnostics:
Channel and tags:
Data sources and pull cadence:
Exclusions:
Change log (anything altered mid-test):
```

## Output
Measurement plan, instrumented links, sensitivity table, reconciled scorecard.

## Exit check
- [ ] Each metric has numerator, denominator, window, source
- [ ] One primary metric per test
- [ ] Channels tagged
- [ ] Owner and test traffic excluded or flagged
- [ ] Sensitivity run; top assumptions identified
- [ ] Orders reconcile with payouts

## Stop and ask
Connecting analytics accounts, adding tracking to public pages, or sharing any customer data.
