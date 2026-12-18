# Skill 12: Hypotheses and Experiments

## Purpose
Treat every product decision as an experiment. State what would prove you wrong before you look at data, so the result decides, not the hope.

## Use when
Stage 2 (choose the test), Stage 4 (before any spend) and Stage 6 (running and reading tests). Load with [06-model-economics.md](06-model-economics.md) and [13-metrics-and-instrumentation.md](13-metrics-and-instrumentation.md).

## Core principles
1. **Falsifiable or it does not count.** A hypothesis names a measurable outcome and a threshold that would refute it.
2. **Pre-register.** Write the metric, threshold, sample, duration and decision rule before the test starts. Do not change them after seeing results.
3. **Test the riskiest assumption first,** the one that kills the business if wrong and is cheapest to test.
4. **One variable at a time.** Change one thing per test or you learn nothing.
5. **Small samples are weak evidence.** Report intervals, not just point estimates.
6. **Negative results are results.** Log them with equal care.

## Steps
1. **List assumptions** behind the offer: buyer has the problem, buyer will pay the price, buyer can be reached at an affordable cost, we can deliver at the stated cost, refunds stay low.
2. **Rank by risk:** impact if wrong x uncertainty. Test the top one first.
3. **Write each as a hypothesis** in the registry below.
4. **Design the cheapest test** that can refute it: public-data check, fake-door page, preorder, small bounded traffic, direct buyer conversation. Prefer reversible, low-cost tests.
5. **Set the decision rule in advance:** what result means proceed, revise, or kill.
6. **Size the test.** To estimate a conversion rate p within margin E at about 95% confidence: n = 1.96^2 x p(1-p) / E^2. Example: p = 2%, E = 1 point gives n of about 750 visitors. If the budget cannot buy n, say the test can only detect large effects and size the claim accordingly.
7. **Zero events.** After n trials with 0 conversions, the 95% upper bound on the true rate is about 3/n (rule of three). 100 clicks and no orders means the rate could still be up to 3%. It does not prove the rate is zero.
8. **Small counts.** Use a Wilson interval, not a plain percentage, when counts are under about 30.
9. **Run to the pre-set stopping point.** Do not stop early because early numbers look good.
10. **Read the result against the rule,** not against hope. Check for confounds: single traffic source, novelty, timing, tiny sample, owner or friends buying.
11. **Log and decide:** proceed, revise (one change, new hypothesis), or kill. Record what you learned.

## Hypothesis registry template

| ID | Hypothesis (falsifiable) | Riskiness (impact x uncertainty) | Metric | Refute threshold | Sample / duration / budget | Decision rule | Status | Result (observed) | Decision |
|----|---------------------------|----------------------------------|--------|------------------|----------------------------|---------------|--------|--------------------|----------|

**Example row:** "At $2.99, at least 2% of visitors from channel X buy within 14 days." Refute: under 0.5% with at least 600 visitors. Proceed: 2% or more. Revise price or page: between. Kill the channel: under 0.5%.

## Experiment ladder (cheapest first)
1. Desk research and public evidence (labeled weak)
2. Buyer conversations with a fixed question script
3. Fake door or preorder page measuring click and intent
4. Bounded paid or organic traffic to the real draft
5. Real sales and refunds

Move up the ladder only when the lower rung passed.

## Output
Updated hypothesis registry, pre-registered test plan, dated results and decisions.

## Exit check
- [ ] Every hypothesis falsifiable with a numeric threshold
- [ ] Decision rule written before the test
- [ ] Sample need computed, and gap to the budget stated
- [ ] Results reported with intervals and confounds
- [ ] Decision logged, including kills

## Stop and ask
Any spend, public post or outreach needed to run the test.
