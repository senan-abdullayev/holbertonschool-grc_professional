# Memo: Residual Payment Risk Through Peak

**To:** Operations Director
**From:** Cyber risk analyst, on behalf of the CRO
**Copy:** CFO
**Date:** 2026-12-16
**Decision needed by:** 2026-12-21

## 1. Your concern is right

You have said you will not accept residual risk. I understand why. If stores cannot take payments at peak, your teams face the queues, the abandoned baskets and the customers, and the loss lands in your results. Our own evidence supports your worry:

- The only timed restore of the central payment database took **260 minutes**. Store payments need recovery within **120 minutes** (P2 business impact analysis, EVR-P2-0005).
- **5 of 20 stores** have no offline card mode, so they stop selling when the central platform is down (EVR-P2-0002).
- Gift cards at every store depend on a separate on-site server (EVR-P2-0003).

Nothing in this memo asks you to treat that as acceptable without a decision.

## 2. One exposure the budget cannot remove before peak

**Payment outage during peak: EUR 452,614 to 2,049,019 of modelled annual loss remains**, even after the funded treatments.

| | Annual loss range (EUR) | Source |
|---|---|---|
| Before treatment | 587,811 to 2,661,064 | P3 `ranges.csv`, `payment_outage` |
| At peak, after T04 restore hardening (EUR 118,000, complete 2027-02-08) | **452,614 to 2,049,019** | plan.md, value.csv |
| After T02 payment failover (EUR 165,000, complete 2027-03-15) | 294,199 to 1,331,863 | plan.md, value.csv |

Why more cannot be done before peak:
- **T02 takes 84 days** and **T09 (POS renewal) takes 98 days**. Both finish after the roughly 56-day pre-peak window (D05). No amount of money makes them finish sooner.
- The approved ceiling is **EUR 600,000** against EUR 1,200,000 of proposals (D02). The funded set already uses EUR 529,000.

These figures are modelled ranges from synthetic treatment assumptions (D01), not observed losses. The true figure could be lower or higher.

## 3. Why we cannot say the risk is zero

- **Refusing the risk does not remove it.** On the first day of peak, the payment exposure above exists whether or not anyone signs for it. The only question is whether it is carried knowingly, with an owner, or carried unknowingly, with none.
- **Every control can fail.** Even with all ten proposals funded, residual risk would remain.
- **Insurance does not make it zero.** The quote (D04) is not bound. It has a EUR 150,000 deductible and a 12-hour business-interruption waiting period. It would pay part of the money lost, but it would not keep stores selling.
- **The decision has a formal owner.** Under D03, the CFO approves major financial exposures, and the committee approves appetite breaches. A refusal from operations is an important objection, but it neither accepts nor rejects the risk (D02).

## 4. The choice we need

Please choose one of the following by **2026-12-21**. Your choice goes to the **CFO**, who holds the authority to decide.

| Option | What it means | Cost and trade-off |
|---|---|---|
| **A. Support acceptance with interim controls** (recommended) | You support the CFO accepting the A1 payment residual until 2027-03-31, with interim controls: a manual trading and escalation drill, an offline-mode review at the 5 stores, and a POS change freeze through peak | No extra spend. Residual stays at EUR 452,614 to 2,049,019 at peak |
| **B. Reprioritise within EUR 600,000** | You name a funded treatment to drop in favour of a payment control | The EUR 71,000 contingency cannot buy T09 (EUR 137,000), and T09 still finishes after peak. Dropping T03 or T05 raises loyalty or supplier exposure instead |
| **C. Ask the CFO for more budget** | You request funding above the EUR 600,000 ceiling | Needs CFO approval (D02). It still cannot make T02 or T09 finish before peak |

If no choice is made, the risk is **still carried through peak**, and memo A1 in acceptance.md stays **pending**. Your objection will be recorded against it and reported to the CFO and the CRO.

## 5. What would change the recommendation

- A second timed restore within 120 minutes, which would shrink the peak residual.
- A faster vendor delivery date for T02 or T09.
- A finance review showing the P3 payment range is too high or too low.
- A bound insurance policy, with its terms confirmed.

I am happy to walk through the figures with you and the CFO before 2026-12-21.
