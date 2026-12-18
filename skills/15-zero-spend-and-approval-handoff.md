# Skill 15: Zero-Spend Build and Approval Handoff

## Purpose
Do everything that can be done without a payment method. Stop at the exact point where money, a card, or an admin decision is needed, and hand the admin a package they can approve in minutes.

## Principle
**Spend is the last gate, not the first step.** Every payment-dependent action is fully prepared, verified and queued, then paused. The admin approves, and execution is a short, pre-scripted sequence.

## Use when
Every run. Applies from Stage 0 to Stage 6.

## Part A: Zero-spend execution

1. **Default to free.** Use free tiers, free tools, public data and existing accounts. Choose a paid tool only when no free option works, and say why.
2. **Classify every action** before starting:
   - **Free and reversible:** do it.
   - **Free but irreversible or public** (publishing, posting, sending, sharing): prepare, then wait for approval.
   - **Costs money:** prepare fully, do not execute.
   - **Owner-only** (sign-in, identity, payout, card entry): prepare the steps, hand off.
3. **Build to the edge.** Product, sample, listing draft, scorecard, measurement plan, ad copy and creative, audience and targeting plan, campaign structure, landing page, scripts and video all get finished without paying.
4. **Pre-stage the paid step.** Open the target form or console up to the payment screen where the platform allows. Fill in everything that does not charge. Do not enter, request or store payment details. Record the exact screen and the single click that remains.
5. **Check free-tier limits and trial terms** before relying on them. Note any auto-renewal or card requirement for a trial. Do not start a trial that requires a card without approval.
6. **Verify the draft state:** reload each prepared item and confirm nothing is live, charging or scheduled.

## Part B: The approval package

Create one document (in the working folder, named `approval-package_vN_date`) containing:

1. **Summary (3 lines):** what is ready, what needs approval, total ask.
2. **Spend requests,** one row each:

| ID | Item | Vendor | Amount (one-time / recurring) | Purpose | Hypothesis it tests (ID) | Refute / success threshold | Cap and duration | Evidence behind it | Cheaper alternative | Risk and how to stop | Status |
|----|------|--------|-------------------------------|---------|--------------------------|----------------------------|------------------|--------------------|---------------------|----------------------|--------|

3. **Total** at the cap, plus the worst-case loss if the hypothesis is refuted.
4. **Expected value logic,** labeled assumption: what the model says at low / base / high, from [13-metrics-and-instrumentation.md](13-metrics-and-instrumentation.md).
5. **Non-spend approvals** needed: publication, posting, outreach, sharing, terms.
6. **Owner-only steps** with exact click paths.
7. **Execution runbook** for after approval: numbered steps, each with the target screen, the value to enter, and the verification to run. Include the stop condition and the rollback.
8. **What is already done** and verified, with links to artifacts.
9. **Decision options for the admin:** approve all, approve partially (which IDs), change the cap, decline. State the default if there is no answer: nothing executes.

## Part C: After approval

1. Record the approval in the decision log: who, when, which IDs, amount, cap.
2. Execute only the approved items, only up to the cap, following the runbook.
3. Log actual spend against the cap after each step. Stop at the cap or at the stop condition.
4. Verify each action took effect and nothing else changed. Update the scorecard.
5. Report results against the pre-registered threshold. Request any further spend through a new package.

## Rules
- Approval is specific to an item, amount, vendor and cap. It does not carry to a new run.
- Never enter, request, store or guess payment details. The admin or owner enters them.
- Never exceed the cap. Never auto-renew or auto-scale.
- If an item turns out to cost more than listed, stop and re-request.
- Ask once, with everything needed, not piecemeal.

## Output
Finished artifacts in draft state, a complete approval package, an execution runbook.

## Exit check
- [ ] Every action classified (free / public / paid / owner-only)
- [ ] All non-payment work finished and verified
- [ ] Paid steps staged with nothing charged or live
- [ ] Each spend row has amount, cap, hypothesis, threshold, alternative, stop rule
- [ ] Runbook is executable by someone who did none of the earlier work
- [ ] Default on no answer is "nothing executes"

## Stop and ask
This skill is the ask. The admin approves, then execution begins.
