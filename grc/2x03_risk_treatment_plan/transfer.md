# Transfer: Risk Treatment for a Software Company on Half the Budget

**Scenario:** A software-as-a-service company must treat its top three risks with only half of a proposed budget.

**Status:** This document applies the method to a new organization. No company records were supplied, so every figure is an illustrative working assumption, labelled as such. None is evidence. No Oriana identifiers, records or results are reused.

## 1. Business objectives

The company sells a subscription platform to business customers. Its objectives are:

1. **Keep the platform available.** Customers depend on it daily, and contracts carry service-level credits.
2. **Protect customer data.** A breach causes regulatory exposure, contract breaches and lost renewals.
3. **Ship software safely.** Frequent releases are a selling point, and the release pipeline must not become a way in.
4. **Grow recurring revenue.** Renewals and new sales depend on passing customer security reviews.
5. **Spend within the approved budget.** Treatment spending competes with product investment.

## 2. Working assumptions

| # | Assumption | How to confirm |
|---|---|---|
| A1 | The top three risks are: (R1) customer data breach through compromised staff or admin credentials; (R2) platform outage from ransomware or destructive attack; (R3) compromise of the build and release pipeline or a third-party software component | Risk register and the last risk assessment |
| A2 | Proposed treatments total about **EUR 800,000**; the approved budget is about **EUR 400,000** (illustrative) | Finance approval record |
| A3 | Loss estimates exist as ranges, not single numbers, and are uncertain | Quantified risk register |
| A4 | Admin and engineer accounts can reach production and the pipeline | Identity export of privileged and pipeline accounts |
| A5 | Backups run, but a full timed restore of the platform has not been proven | Backup reports and restore test records |
| A6 | A cyber insurance quote is under consideration and carries conditions | The quote's exact wording |
| A7 | A written delegation says who can accept residual risk | Governance or delegation document |

## 3. Illustrative treatment options and overlaps

Costs and lead times are illustrative only. They show the method, not the company's real figures.

| Option | Risk treated | Illustrative cost (EUR) | Lead time | Overlaps with |
|---|---|---:|---|---|
| O1. Enforced MFA and single sign-on for staff, admins and pipeline accounts | R1, R3 | 90,000 | 4 weeks | O2 (same login pathway) |
| O2. Phishing-resistant hardware keys for admins | R1 | 60,000 | 6 weeks | O1 |
| O3. Immutable backups and a timed full restore test | R2 | 120,000 | 8 weeks | None |
| O4. Endpoint detection and response | R1, R2 | 150,000 | 10 weeks | O5 (same detection outcome) |
| O5. Security monitoring and analytics platform | R1, R2 | 180,000 | 16 weeks | O4 |
| O6. Signed builds, pipeline hardening and dependency scanning | R3 | 110,000 | 8 weeks | Partly O1 (pipeline logins) |
| O7. Insurance premium | Financial share of R1, R2 | 90,000 per year | On binding | None; shares loss, does not reduce it |

**Overlap rule:** O1 and O2 protect the same login pathway, and O4 and O5 aim at the same detection outcome. Their advertised reductions are not added. The second option in each pair is valued only on the risk left after the first.

## 4. Proposed portfolio within the half budget

| Decision | Options | Illustrative total (EUR) | Reason |
|---|---|---:|---|
| **Fund** | O1, O3, O6 | 320,000 | One strong control per top risk. Each finishes within about two months. No overlap inside the set. O1 is likely to be an insurance condition |
| **Fund if a condition holds** | O7 insurance | 90,000 (exceeds remaining budget if all bought) | Buy only if O1 meets the warranty wording, and if finance agrees the premium is worth the shared loss. Otherwise defer |
| **Defer** | O2, O4, O5 | 390,000 | O2 adds little after O1. O4 and O5 overlap, are costly and slow. Revisit O4 next cycle |

The portfolio covers each top risk once instead of stacking overlapping controls on one risk. The total stays inside the illustrative EUR 400,000 ceiling unless insurance is added, which then needs a funding decision.

## 5. Authorized retention

- Whatever is not funded is **retained** risk. It does not disappear.
- Retention must be accepted by the person whose delegation covers the size of the exposure. For example, a product or engineering executive for smaller residuals, the CFO for major financial exposure, and the board or risk committee for anything outside risk appetite.
- Each acceptance needs a named owner, an expiry date, the assumptions it relies on and a trigger for reconsideration.
- An approval from someone outside their delegation, such as an engineering lead signing for a company-wide exposure, is **pending**, not approved.
- A manager who refuses to accept residual risk is raising a valid concern. The refusal is routed to the correct authority. It does not make the risk zero.

## 6. Limits of insurance as risk sharing

1. **It shares financial loss. It does not reduce how often incidents happen or how badly they disrupt customers.**
2. **It is conditional.** A warranty such as "MFA enforced for all admin and remote accounts" must be met before the policy starts. An unmet condition can void cover.
3. **It has deductibles, sublimits, waiting periods and exclusions.** The amount paid is usually far below the headline limit. Exclusions often cover acts of war, state-backed attacks or failures of uncovered suppliers.
4. **It does not cover reputation, lost renewals or customer trust** in full, if at all.
5. **A quote is not a bound policy.** Nothing is transferred until the policy is bound on the stated terms.

## 7. Scenario and measurement choices

1. **Measure enforcement, not enrollment.** For O1, count the full population of privileged, engineer and pipeline accounts that are actually enforced, from an identity export that names both populations. Registered accounts are not protected accounts.
2. **Value overlapping options together.** Calculate the combined effect of O1 and O2 (and O4 and O5) on the risk left after the first control, instead of adding their advertised percentages.
3. **Credit benefits by date.** A control counts toward a period only once it is complete. A 16-week project cannot reduce risk in a quarter that ends in 8 weeks.
4. **Prove recovery with a timed restore.** For R2, measure a full timed restore of the platform, with start, end and elapsed time, before claiming recovery capability. Job success reports are not enough.
5. **Keep ranges and confidence.** Express each risk and each benefit as a low to high range with a confidence level, so reviewers can see where the decision is fragile.

## 8. Two facts to request before finalising

1. **The exact insurance quote wording**: warranty conditions, inception date, deductible, sublimits, waiting period and exclusions. This decides whether O7 is worth buying and whether O1 must be finished first.
2. **The quantified loss ranges and confidence for R1, R2 and R3**, with the basis for each, from the risk register. Without them, the value per euro of each option and the size of the retained exposure cannot be calculated.

## 9. What is measured and what is hypothesised

| Must be measured | Merely hypothesised until then |
|---|---|
| Enforcement rate across the full privileged and pipeline population | That O1 meets the insurance warranty |
| Timed full restore duration | That O3 brings recovery within the business tolerance |
| Actual option costs and delivery dates | That the funded set fits the budget and finishes in time |
| Loss ranges per risk | That the portfolio gives the best reduction per euro |

## 10. What would change the recommendation

- A risk register showing R3 is much smaller than assumed, which would free budget for O4.
- An insurance quote with no MFA warranty, which would change the urgency of O1.
- A restore test that already meets the business tolerance, which would make O3 lower priority.
- A higher approved budget, which would bring O4 into the funded set.
