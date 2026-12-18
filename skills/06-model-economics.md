# Skill 06: Model the Economics

## Purpose
Know what a sale is worth and what a click can cost before buying any traffic. Every input is an assumption until measured.

## Use when
After the product exists (or the offer card is firm) and before any paid test.

## Inputs
Price hypothesis, platform fee schedule (recheck the account's current one), budget ceiling.

## Steps
0. **Take the price range** (low / likely / high) from [14-momentum-and-price-range.md](14-momentum-and-price-range.md) and model each price point.
1. **Build a scorecard in Sheets** with columns for: price, platform percentage fee, fixed fee per order, payment processing fees, refund rate, other variable costs, conversion rate, traffic cost, impressions, clicks, orders, net result.
2. **Recheck the fee schedule** on the platform's official page. Record the date and URL. Fees change.
3. **Net per order** = price minus percentage fees, minus fixed fees, minus other variable costs.
4. **Break-even cost per click (CPC)** = net per order x click-to-purchase conversion rate. This is before fixed costs and taxes.
5. **Run scenarios.** At minimum: low, mid and high conversion, and a refund scenario. Label each input "assumption" or "measured".
6. **Bound the test:** budget, duration, success criterion. Keep spend inside the approved ceiling.
7. **Keep unobserved fields blank.** Do not present arithmetic as a quote, forecast or actual performance.
8. **No ads without authorization.** If channel, budget or payment method is not approved, continue on reversible drafts only and package the request per [15-zero-spend-and-approval-handoff.md](15-zero-spend-and-approval-handoff.md).

## Worked example (illustration only, not a quote or forecast)
Under the then-displayed Gumroad bank-account assumptions of 10% plus $0.50 and 2.9% plus $0.30, a $2.99 sale leaves about $1.80 before refunds and other costs. At an illustrative 2% click-to-purchase conversion, break-even CPC is about $0.036 (1.80 x 0.02). Rates and conversion must be checked again before use.

## Scorecard template

| Input | Value | Type (assumption / measured) | Source and date |
|-------|-------|------------------------------|-----------------|
| Price | | | |
| Percentage fee | | | |
| Fixed fee | | | |
| Processing fees | | | |
| Refund rate | | | |
| Other variable cost | | | |
| Net per order | | calculated | |
| Click-to-purchase conversion | | | |
| Break-even CPC | | calculated | |

| Scenario | Conversion | Refund rate | Net per order | Break-even CPC |
|----------|-----------|-------------|---------------|----------------|
| Low | | | | |
| Mid | | | | |
| High | | | | |

## Output
Scorecard, scenarios, assumptions list, bounded test plan.

## Exit check
- [ ] Fee schedule rechecked and dated
- [ ] Formulas shown and correct
- [ ] Several scenarios, not one
- [ ] Every input labeled assumption or measured
- [ ] Test budget, duration and success criterion defined
- [ ] No unauthorized spend

## Stop and ask
Channel, budget and payment method approval before any paid test.
