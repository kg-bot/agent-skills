# Project records and decision rules

Respect existing conventions. For new projects use docs/validation/ and create only the files needed for the current work. A small project can use one validation.md with the same headings. Keep private notes outside public repositories.

| File | Record |
|---|---|
| 00-idea-assessment.md | Buyer, occasion, user, current workaround, claim, counterargument, risky assumption |
| 01-market-research.md | Segment, channels, dated sources, reachable demand range and uncertainty |
| 02-competitors.md | Alternative, job, paid and free limits, recurring complaint, evidence quality |
| 03-prototype.md | Version, task, tested value, omitted features, exposure and accessibility |
| 04-private-testing.md | Protocol, anonymous observations, friction, fixes, retest |
| 05-independent-testing.md | Screener, source, incentive, order, consent, budget, counts |
| 06-payment-validation.md | Offer, channel, exposure, price, settled payments, refunds, costs, repeat use |
| 07-decision.md | Dated verdict, supporting and opposing evidence, next risk, investment cap |
| lessons-learned.md | Transferable lesson, evidence, scope, exception, proposed future check |

## Experiment card

- Date, version, owner, decision and deadline
- Hypothesis and strongest alternative explanation
- Eligible group, recruitment source, exclusions, incentive and planned sample
- Task, control, assignment, data minimization and consent
- Primary event, denominator, window, missing-data handling and guardrail
- Pass, fail and inconclusive rules tied to the next investment
- Maximum duration, spend and stopping rule
- Actual counts, deviations, contradictory evidence and observations
- Verdict, next action and date for reassessment

## Anonymous observation log

| Code | Cohort | Version/order | Eligible | Attempted | Unassisted finish | Seconds | Choice | Commitment | Friction |
|---|---|---|---|---|---|---|---|---|---|

Separate eligible starts, attempts, assisted finishes, skips, unique purchasers, orders and refunds. Define when timing starts and stops. Report median time only with the timed sample size. Flag missing data, modified versions and possible selection effects. Use unknown for missing figures. Preserve zeros when measured.

## Economics

Compute contribution per order from revenue retained after indirect tax, fees, refunds, delivery and variable support. Avoid subtracting the same cost twice. Divide channel spend by new paying customers for acquisition cost. With zero buyers this ratio is undefined. Estimate break-even conversion as cost per eligible visit divided by positive contribution per acquired buyer before acquisition costs. State assumptions. A nonpositive contribution requires revisiting the offer. For subscriptions use observed retention over a stated horizon and show a downside case. For a marketplace test both sides and track successful matches.

## Worked example — synthetic data

A founder wants to automate a $20 reporting service. Suppose $5 covers variable costs and each eligible visit costs $0.75. One order per buyer leaves $15 before acquisition. Break-even conversion is 5% before fixed costs. A pass rule for further spend needs headroom above that floor.

Of 12 independent visitors, 9 attempted a task and 6 finished unaided. Report 6/9 among attempts and 6/12 among visitors. Four said they would pay. If no checkout was offered, paid conversion is unknown. Recommend a small manually delivered paid pilot if authorized. If all 12 saw a real offer and none bought, report 0/12, investigate the barrier and limit further spend. Neither result establishes a population conversion rate.
