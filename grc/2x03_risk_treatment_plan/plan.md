# Oriana Retail Group: Risk Treatment Plan

## 1. Decision summary

- **Total proposed:** EUR 1,200,000 across ten options (T01 to T10).
- **Approved ceiling:** EUR 600,000 (D02).
- **Recommended for funding:** T01, T04, T02, T03, T05, for **EUR 529,000**. EUR 71,000 stays unallocated.
- **Deferred:** T09, T08, T07, T06, T10, for EUR 671,000.
- **Executed:** T01's MFA enforcement change was approved by the CIO and applied (RFC-P4-0003). The post-change export EVR-P4-0002 shows 28 of 28 in-scope identities registered and enforced.
- **Not yet decided:** funding approvals for T04, T02, T03 and T05, and acceptance of the residual exposure. This plan proposes them. It does not grant them.

- **Residual-risk status:** pending for all ten options and accepted for none. Each row in section 3 names the acceptance authority and the reason. Pending is the final recorded status of this plan until that authority signs (D03), and a proposal cannot convert it to accepted.

## 2. Basis

| Input | Source |
|---|---|
| Costs, lead times, reduction percentages, overlap groups, authority | `data/treatment_options.csv` |
| Annual loss ranges | P3 `ranges.csv` |
| Ranking and incremental benefit | `value.csv` |
| Ceiling / delegation / warranty / peak rule | D02 / D03 / D04 / D05 |
| MFA state before and after | EVR-P4-0001, EVR-P4-0002 |

**Dates.** T01 dates are actual, from RFC-P4-0003. The pack gives lead times but no start dates, so the other dates assume a proposed programme start of **2026-12-21** (a planning assumption for approvers to confirm or change). Completion is start date plus lead time. The pre-peak window is about 56 days, ending about **2027-02-15** on this assumption. If the start moves, every proposed date moves with it.

**Scenario mapping.** `credential_stuffing` is mapped to P3 `loyalty_credential_abuse`, `supplier_event` to `supplier_incident`, and `ransomware` to `warehouse_ransomware`. `customer_identity` (T01) has no matching P3 scenario.

## 3. The ten options

"Residual" is the modelled annual loss left in the option's P3 scenario once the funded set for that scenario is complete.

| Rank | Option | Cost (EUR) | Decision | Owner | Approval | Start | Completion | Lead time | Reason | Interim control (proposed) | Overlap / dependency | Residual exposure (EUR per year) | Residual-risk status and reason |
|---|---|---:|---|---|---|---|---|---:|---|---|---|---|---|
| 1 | T01 MFA enforcement | 85,000 | Funded, change applied | CIO | **Approved by CIO**, RFC-P4-0003 | Executed 2026-12-16 17:37 UTC | Post-check passed 2026-12-16; recorded effective date 2026-10-28 (see section 4) | 28 days (proposal estimate) | Warranty condition in D04; 9 of 28 identities were not enforced | Re-run the enforcement export before binding and monthly after | New admin or remote-access identities must be enforced on creation | No EUR estimate (no matching P3 scenario); 0 of 28 in-scope identities unenforced after RFC-P4-0003 (EVR-P4-0002); identities outside the two populations not assessed | **PENDING** acceptance by CIO as service executive. Reason: enforcement is verified, but compromise of MFA-protected accounts and identities outside the two populations remain possible, and the effective-date gap in section 4 is unresolved |
| 2 | T04 Restore hardening | 118,000 | Funded | Service executive, payment | Pending: service executive approval required (D03) | 2026-12-21 (proposed) | 2027-02-08 (proposed) | 49 days | Largest modelled benefit that can complete before peak | Rehearse manual trading and escalation for a payment outage until Day 49 | First control on `payment_outage` | 452,614 to 2,049,019 after T04 alone | **PENDING** acceptance by payment service executive, escalating to CFO as major exposure. Reason: up to EUR 2,049,019 a year remains after T04 alone, and funding approval has not been given |
| 3 | T02 Payment failover | 165,000 | Funded | Service executive, payment | Pending: service executive approval required (D03) | 2026-12-21 (proposed) | 2027-03-15 (proposed) | 84 days | Large modelled benefit after T04 | T04 plus manual trading procedure through peak; no failover credit at peak | Applied to the risk remaining after T04 | 294,199 to 1,331,863 after T04 and T02, **post-peak only** | **PENDING** acceptance by payment service executive, escalating to CFO as major exposure. Reason: completes after peak, so peak-season risk is retained and up to EUR 1,331,863 a year remains after completion |
| 4 | T03 Bot and abuse mitigation | 92,000 | Funded | Service executive, loyalty | Pending: service executive approval required (D03) | 2026-12-21 (proposed) | 2027-01-25 (proposed) | 35 days | Completes before peak; strongest AUTH-LO control | Manual review of unusual loyalty redemptions until Day 35 | AUTH-LO with T07; percentages not added | 0 to 104,781 | **PENDING** acceptance by loyalty service executive within delegation. Reason: T03 reduces credential abuse by an assumed 39%, leaving up to EUR 104,781 a year |
| 5 | T05 Supplier incident response | 69,000 | Funded | Service executive, third party | Pending: service executive approval required (D03) | 2026-12-21 (proposed) | 2027-01-20 (proposed) | 30 days | Completes before peak at moderate cost | Confirm supplier emergency contacts and escalation route now | None declared | 0 to 224,929 | **PENDING** acceptance by third-party service executive within delegation. Reason: T05 reduces supplier incident loss by an assumed 18%, leaving up to EUR 224,929 a year |
| 6 | T09 Peak-season POS renewal | 137,000 | Deferred | Service executive, POS | Not approved for funding; residual acceptance pending at the D03 tier | Deferred; review 2026-12-21 | 2027-03-29 if funded on 2026-12-21 | 98 days | Cannot complete before peak (D01, D05). Pre-peak benefit: none. Post-peak benefit if funded after T04 and T02: 47,072 to 213,098 | Freeze non-essential POS changes through peak; spares and manual sale procedure | Third control on `payment_outage`; benefit depends on T04 and T02 | 294,199 to 1,331,863 (payment residual with T04 and T02 funded, T09 deferred) | **PENDING** acceptance by POS service executive, escalating to CFO as major exposure. Reason: deferred because it cannot complete before peak, so its share of the payment-outage residual is retained |
| 7 | T08 Warehouse isolation | 143,000 | Deferred | Service executive, warehouse | Not approved for funding; residual acceptance pending at the D03 tier | Deferred; review 2026-12-21 | 2027-02-22 if funded on 2026-12-21 | 63 days | Misses the pre-peak window; low-confidence scenario with a zero low bound | Review warehouse remote access and confirm offline backups | Shares `ransomware` with T06 | 0 to 197,405 (untreated) | **PENDING** acceptance by warehouse service executive within delegation, or committee if outside appetite. Reason: deferred for lead time and low-confidence benefit, so up to EUR 197,405 a year is untreated |
| 8 | T07 Loyalty fraud rules | 79,000 | Deferred | Service executive, loyalty | Not approved for funding; residual acceptance pending at the D03 tier | Deferred; review 2026-12-21 | 2027-01-28 if funded on 2026-12-21 | 38 days | Same pathway as funded T03; incremental benefit only 0 to 27,243 | Monitor redemption anomalies under T03 | AUTH-LO with T03; do not sum 39% and 26% | 0 to 104,781 (loyalty residual with T03 funded, T07 deferred) | **PENDING** acceptance by loyalty service executive within delegation. Reason: deferred because it overlaps funded T03, so the loyalty residual of up to EUR 104,781 a year is retained |
| 9 | T06 Store segmentation | 174,000 | Deferred | Service executive, store network | Not approved for funding; residual acceptance pending at the D03 tier | Deferred; review 2026-12-21 | 2027-04-12 if funded on 2026-12-21 | 112 days | Highest cost, longest lead time, misses peak | Change freeze and store isolation playbook for peak | After T08; `warehouse_ransomware` is only a proxy for store-network risk | 0 to 197,405 (untreated, proxy) | **PENDING** acceptance by store network service executive, or committee if outside appetite. Reason: deferred for cost and a 112-day lead time, so store-network ransomware exposure is untreated |
| 10 | T10 SIEM analytics | 138,000 | Deferred | Service executive, monitoring | Not approved for funding; residual acceptance pending at the D03 tier | Deferred; review 2026-12-21 | 2027-02-14 if funded on 2026-12-21 | 55 days | Lowest modelled value per euro (0 to 22,004 after T03) | Manual review of authentication alerts through peak | Same scenario as T03 and T07 | 0 to 104,781 (loyalty residual with T03 funded, T10 deferred) | **PENDING** acceptance by monitoring service executive within delegation. Reason: deferred for lowest modelled value per euro, so detection is not improved and the loyalty residual is retained |

## 4. MFA enforcement change: evidence

| Step | Record | Result |
|---|---|---|
| State before | EVR-P4-0001, 2026-12-15 23:40:50 UTC | 28 in scope, 25 registered, **19 enforced** |
| Routed to the CISO | RFC-P4-0001 | **Rejected**: outside the CISO's delegated authority |
| Submitted with no approver | RFC-P4-0002 | **Rejected**: no approver selected |
| Routed to the CIO | RFC-P4-0003, 2026-12-16 17:37:04 UTC | **Approved and applied**; post-implementation check passed |
| State after | EVR-P4-0002, 2026-12-16 17:37:04 UTC; population hash `c1c18707e4bbe4e601f469819357ec7e57f5e0ba88114e1c109879b3ad6e5f00` | 28 in scope, 28 registered, **28 enforced, 0 not enforced** |

- **Populations:** 12 privileged administrators and 20 remote-access identities, 4 in both groups, 28 unique identities.
- **Rollback, as submitted:** "Revert Conditional MFA policy to pre-change snapshot EVR-P4-0001; IAM lead executes within 30 min; CIO notified". A rollback takes Oriana out of compliance with the warranty, so the insurer and the CRO would need to be told.
- **Dependencies:** CIO approval; every in-scope identity able to complete MFA; a process that enforces MFA on new admin and remote-access identities.

### Timing limitation

The change request recorded a planned effective date of **2026-10-28**, before the assumed policy inception of **2026-11-01**. The system timestamps show that approval, execution and the post-change export all happened on **2026-12-16**.

The lab's warranty check passed on the recorded effective date. The evidence does **not** show that MFA was enforced on any day between 2026-10-28 and 2026-12-16. If a real policy had incepted on 2026-11-01, the warranty would not have been met on that date. Before any policy is bound, inception must be set after the verified enforcement time, or the position must be disclosed to the insurer. The 2026-11-01 inception date is itself an authored assumption; D04 is a quote with no date.

## 5. Residual exposure for the whole programme

Modelled annual loss in EUR, from P3 ranges and the funded percentages.

| P3 scenario | Before | At peak (T04, T03, T05 complete) | Post-peak (T02 also complete) |
|---|---|---|---|
| Payment outage | 587,811 to 2,661,064 | 452,614 to 2,049,019 | 294,199 to 1,331,863 |
| Gift-card fraud | 360,984 to 2,163,725 | 360,984 to 2,163,725 | 360,984 to 2,163,725 |
| Cloud replica exposure | 474,397 to 2,412,395 | 474,397 to 2,412,395 | 474,397 to 2,412,395 |
| Loyalty credential abuse | 0 to 171,772 | 0 to 104,781 | 0 to 104,781 |
| Warehouse ransomware | 0 to 197,405 | 0 to 197,405 | 0 to 197,405 |
| Supplier incident | 0 to 274,304 | 0 to 224,929 | 0 to 224,929 |
| **Sum of ranges** | **1,423,192 to 7,880,665** | **1,287,995 to 7,152,254** | **1,129,580 to 6,435,098** |

How to read this:
- The "at peak" column assumes T04, T03 and T05 are approved early enough to finish inside the window. T04 needs 49 of the roughly 56 days, so approval cannot slip by more than about a week.
- The sums add the low ends and the high ends across scenarios. They are simple bounds, not a portfolio loss distribution.
- The reduction percentages are synthetic case assumptions (D01), and three P3 scenarios are low confidence.
- **Gift-card fraud and cloud replica exposure have no proposed treatment at all.** They need a named owner and a separate decision.
- The insurance quote is not credited against any figure here. It is unbound, and carries a EUR 150,000 deductible, a 12-hour waiting period, a EUR 400,000 payment-fraud sub-limit and exclusions (D04).

## 6. Residual acceptance and open actions

| Action | Who | Status |
|---|---|---|
| Approve funding for T04, T02, T03, T05 | Service executives, within delegation (D03) | Pending |
| Accept major residual financial exposure | CFO (D03) | Pending |
| Approve any breach of risk appetite | Committee (D03) | Pending |
| Record the operations director's objection and route it to the correct acceptance tier (D06) | CRO | Pending |
| Assign owners for gift-card fraud and cloud replica exposure | CRO | Open |
| Resolve the effective-date gap before binding insurance | CFO with CIO | Open |

Each acceptance needs a named expiry, assumptions, a treatment owner and a reconsideration trigger (D03).

## 7. Handover to P5

The funded set carried into the Peak Season simulation is **T01, T04, T02, T03 and T05 (EUR 529,000)**. For peak itself, credit only controls that are complete before peak: T01 (applied), and T04, T03 and T05 if approved in time. T02 must not be credited as peak-season mitigation.
