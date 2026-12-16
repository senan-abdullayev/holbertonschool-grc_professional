# Oriana Retail Group: Risk Treatment Plan

## 1. Decision

| Item | Value |
|---|---|
| Approved ceiling (D02) | EUR 600,000 |
| Total proposed (T01 to T10) | EUR 1,200,000 |
| **Funded** | **T01, T04, T02, T03, T05: EUR 529,000** (EUR 71,000 held as contingency within the ceiling) |
| **Deferred** | **T09, T08, T07, T06, T10: EUR 671,000** |
| T01 evidence | CIO approval recorded on RFC-P4-0003; post-change export EVR-P4-0002 records 28 of 28 in-scope identities enforced. This plan cites that evidence; it does not itself change any system |
| Funding approval | T01 approved by the CIO. T04, T02, T03, T05 submitted to their service executives (D03) |
| Residual risk | Every option and every retained scenario has a named acceptance authority and a recorded status. **Status is Pending for all of them: none is accepted until that authority signs** (D03). |

Sources: `data/treatment_options.csv` (costs, lead times, percentages, overlap, authority); P3 `ranges.csv` (annual loss); `value.csv` (ranking and incremental benefit); D02 to D06; EVR-P4-0001, RFC-P4-0003, EVR-P4-0002.

**Dates.** T01 dates are the RFC-P4-0003 and EVR-P4-0002 record dates. The pack gives lead times but no start dates, so the other dates use a proposed programme start of **2026-12-21**. Completion is start plus lead time. The pre-peak window is about 56 days, ending about **2027-02-15**.

**Scenario mapping to P3.** `credential_stuffing` to `loyalty_credential_abuse`, `supplier_event` to `supplier_incident`, `ransomware` to `warehouse_ransomware`. `customer_identity` (T01) has no P3 scenario.

## 2. Continuity with earlier projects

| Project | Input carried forward | How it is used here |
|---|---|---|
| P2 business impact analysis | Timed restore 260 min against a 120 min business RTO for store payments; 5 of 20 stores without offline mode; gift-card authorizer dependency | Reason T04 (restore hardening) and T02 (failover) are funded; payment outage stays the largest residual |
| P3 risk quantification | `ranges.csv` annual loss ranges, reopened in place | Euro values in `value.csv` and residual exposure below |
| P4 (this plan) | Funded set, MFA evidence, residual status | Carried to P5 with the monitoring handoff in section 8 |

P3 values are used as supplied, not re-estimated. Where P3 has no matching scenario (T01), no euro value is given.

## 3. Ten-option decision register

Residual exposure is modelled annual loss in EUR left in the option's P3 scenario.

| ID | Option | Disposition | Cost (EUR) | Business owner | Approval | Start | Completion | Lead time (days) | Reason for disposition | Interim control | Overlap / dependency | Residual exposure (EUR/yr) | Residual risk: status and reason |
|---|---|---|---:|---|---|---|---|---:|---|---|---|---|---|
| T01 | MFA enforcement | **Funded** | 85,000 | CIO | Approved, CIO, RFC-P4-0003 | 2026-12-16 (RFC-P4-0003 record) | 2026-12-16 (enforcement verified, EVR-P4-0002) | 28 | Insurance warranty (D04); 9 of 28 identities were not enforced (EVR-P4-0001) | Monthly enforcement export | CIO approval; new identities enforced on creation | Not estimated in EUR (no P3 scenario); 0 of 28 unenforced | **Pending**, CIO. Reason: identities outside the two populations and the effective-date gap (section 5) remain |
| T04 | Restore hardening | **Funded** | 118,000 | Payment service executive | Pending, payment service executive | 2026-12-21 | 2027-02-08 | 49 | Largest modelled benefit that completes before peak | Manual trading and escalation drill until 2027-02-08 | First control on payment outage | 452,614 to 2,049,019 | **Pending**, CFO (major exposure). Reason: payment outage remains material after T04 |
| T02 | Payment failover | **Funded** | 165,000 | Payment service executive | Pending, payment service executive | 2026-12-21 | 2027-03-15 | 84 | Large benefit after T04; post-peak only | T04 and manual trading through peak | Applied after T04 | 294,199 to 1,331,863 after completion | **Pending**, CFO (major exposure). Reason: no failover during peak; material loss remains after completion |
| T03 | Bot and abuse mitigation | **Funded** | 92,000 | Loyalty service executive | Pending, loyalty service executive | 2026-12-21 | 2027-01-25 | 35 | Completes before peak; strongest AUTH-LO control | Manual review of unusual redemptions until 2027-01-25 | AUTH-LO with T07; percentages not added | 0 to 104,781 | **Pending**, loyalty service executive. Reason: residual is within service delegation |
| T05 | Supplier incident response | **Funded** | 69,000 | Third-party service executive | Pending, third-party service executive | 2026-12-21 | 2027-01-20 | 30 | Completes before peak at low cost | Supplier emergency contacts confirmed now | None declared | 0 to 224,929 | **Pending**, third-party service executive. Reason: residual is within service delegation |
| T09 | Peak-season POS renewal | **Deferred** | 137,000 | POS service executive | Deferral recommended | Review 2027-03-15 | 2027-03-29 if funded 2026-12-21 | 98 | Cannot finish before peak: no pre-peak benefit; post-peak benefit 47,072 to 213,098 | POS change freeze; spares; manual sale procedure | Third control on payment outage, after T04 and T02 | Within payment residual 294,199 to 1,331,863 | **Pending**, CFO (major exposure). Reason: payment-outage share retained through peak |
| T08 | Warehouse isolation | **Deferred** | 143,000 | Warehouse service executive | Deferral recommended | Review 2027-03-15 | 2027-02-22 if funded 2026-12-21 | 63 | Misses pre-peak window; low-confidence scenario | Review warehouse remote access; confirm offline backups | Shares ransomware scenario with T06 | 0 to 197,405 | **Pending**, warehouse service executive; committee if outside appetite. Reason: untreated, low-confidence range |
| T07 | Loyalty fraud rules | **Deferred** | 79,000 | Loyalty service executive | Deferral recommended | Review 2027-03-15 | 2027-01-28 if funded 2026-12-21 | 38 | Overlaps funded T03; incremental 0 to 27,243 only | Anomaly monitoring under T03 | AUTH-LO with T03 | Within loyalty residual 0 to 104,781 | **Pending**, loyalty service executive. Reason: small incremental benefit retained |
| T06 | Store segmentation | **Deferred** | 174,000 | Store network service executive | Deferral recommended | Review 2027-03-15 | 2027-04-12 if funded 2026-12-21 | 112 | Highest cost; longest lead time; misses peak | Change freeze; store isolation playbook | After T08; ransomware scenario is a proxy | 0 to 197,405 (proxy) | **Pending**, store network service executive; committee if outside appetite. Reason: untreated, proxy estimate |
| T10 | SIEM analytics | **Deferred** | 138,000 | Monitoring service executive | Deferral recommended | Review 2027-03-15 | 2027-02-14 if funded 2026-12-21 | 55 | Lowest modelled value per euro (0 to 22,004 after T03) | Manual review of authentication alerts | Same scenario as T03 and T07 | Within loyalty residual 0 to 104,781 | **Pending**, monitoring service executive. Reason: detection not improved; loyalty residual retained |

## 4. Retained scenarios with no option in the register

No option among T01 to T10 addresses these P3 scenarios. They are retained, with this disposition:

| P3 scenario | Disposition | Residual exposure (EUR/yr) | Business owner | Residual risk: status and reason | Reconsideration trigger |
|---|---|---|---|---|---|
| Gift-card fraud | **Retained**; treatment options to be requested for the next cycle | 360,984 to 2,163,725 | Finance service executive (gift-card liability) | **Pending**, CFO (major exposure). Reason: no option in the register; insurance sub-limit EUR 400,000 is unbound | Any gift-card fraud incident, or a costed option |
| Cloud replica exposure | **Retained**; treatment options to be requested for the next cycle | 474,397 to 2,412,395 | CIO | **Pending**, CFO (major exposure); committee if outside appetite. Reason: no option in the register | Any exposure finding, or a costed option |

The EUR 71,000 held within the ceiling is available for a first option on either scenario once one is costed.

## 5. MFA enforcement change (T01)

| Step | Record | Result |
|---|---|---|
| Before | EVR-P4-0001, 2026-12-15 23:40:50 UTC | 28 in scope; 25 registered; **19 enforced** |
| Routed to CISO | RFC-P4-0001 | Rejected: outside the CISO's delegated authority |
| No approver | RFC-P4-0002 | Rejected: no approver selected |
| Routed to CIO | RFC-P4-0003, 2026-12-16 17:37:04 UTC | Approved by the CIO; RFC record shows post-implementation check passed |
| After | EVR-P4-0002, 2026-12-16 17:37:04 UTC; hash `c1c18707e4bbe4e601f469819357ec7e57f5e0ba88114e1c109879b3ad6e5f00` | 28 in scope; 28 registered; **28 enforced; 0 not enforced** |

- **Populations:** 12 privileged administrators and 20 remote-access identities; 4 are in both; 28 unique.
- **Rollback (as submitted):** revert the MFA policy to the pre-change state recorded in EVR-P4-0001; the IAM lead executes within 30 minutes; the CIO is notified. A rollback breaks the warranty, so the insurer and CRO must be told.
- **Dependencies:** CIO approval; all in-scope users able to complete MFA; enforcement applied to new admin and remote-access identities.
- **Timing limitation:** the request recorded a planned effective date of **2026-10-28**, before the assumed inception of **2026-11-01**, and the lab's warranty check passed. The RFC and export timestamps are **2026-12-16**. The evidence does not show enforcement between 2026-10-28 and 2026-12-16. Before a policy is bound, inception must follow the verified enforcement time, or the position must be disclosed to the insurer. The 2026-11-01 date is an authored lab assumption; D04 gives no date.

## 6. Residual exposure for the programme

Modelled annual loss in EUR.

| P3 scenario | Before | At peak (T01, T04, T03, T05 complete) | Post-peak (T02 also complete) |
|---|---|---|---|
| Payment outage | 587,811 to 2,661,064 | 452,614 to 2,049,019 | 294,199 to 1,331,863 |
| Gift-card fraud | 360,984 to 2,163,725 | 360,984 to 2,163,725 | 360,984 to 2,163,725 |
| Cloud replica exposure | 474,397 to 2,412,395 | 474,397 to 2,412,395 | 474,397 to 2,412,395 |
| Loyalty credential abuse | 0 to 171,772 | 0 to 104,781 | 0 to 104,781 |
| Warehouse ransomware | 0 to 197,405 | 0 to 197,405 | 0 to 197,405 |
| Supplier incident | 0 to 274,304 | 0 to 224,929 | 0 to 224,929 |
| **Sum of ranges** | **1,423,192 to 7,880,665** | **1,287,995 to 7,152,254** | **1,129,580 to 6,435,098** |

- The peak column assumes T04, T03 and T05 are approved by 2026-12-21. T04 needs 49 of the 56 days, so approval can slip by about a week at most.
- Sums add low ends and high ends. They are bounds, not a loss distribution.
- Reduction percentages are synthetic case assumptions (D01); three P3 scenarios are low confidence.
- Insurance is not credited. The quote is unbound, with a EUR 150,000 deductible, a 12-hour waiting period, a EUR 400,000 payment-fraud sub-limit and exclusions (D04).

## 7. Acceptance record

| Acceptance | Authority (D03) | Covers | Status | Expiry and trigger |
|---|---|---|---|---|
| Residual within service delegation | Service executives | T03, T05, T07, T08, T10 rows | Pending signature | 2027-03-15 review, or any related incident |
| Major financial exposure | CFO | T01, T04, T02, T09 rows; gift-card fraud; cloud replica exposure | Pending signature | 2027-03-15 review, or loss estimates change |
| Appetite breach | Committee | Any row the CFO rules outside appetite (T08, T06, cloud replica exposure) | Pending signature | Next committee meeting |
| Operations director objection (D06) | Recorded; routed to the CFO | Payment outage | Objection noted; the director is not the acceptance authority for a major exposure | Resolved by the CFO decision above |

Each acceptance must record a named expiry, assumptions, treatment owner and reconsideration trigger (D03).

## 8. Handover to P5

Funded set for the Peak Season simulation: **T01, T04, T02, T03, T05 (EUR 529,000)**. At peak, credit only T01 (enforcement verified in EVR-P4-0002, subject to the monitoring below) and T04, T03, T05 (if approved by 2026-12-21). Do not credit T02 or T09 as peak-season mitigation.

### Monitoring handoff to P5

| Measure | Source | Owner | Frequency | Trigger for action |
|---|---|---|---|---|
| MFA enforcement, both populations | Identity provider export (as EVR-P4-0002) | CIO | Monthly and before insurance binding | Any identity not enforced |
| T04 / T03 / T05 completion | Programme delivery calendar (D05) | Each service executive | Weekly until peak | Completion later than 2027-02-15 |
| Timed restore against RTO | Backup platform timed restore | Payment service executive | After T04 completes | Restore longer than the business RTO |
| Residual acceptance status | Acceptance record (section 7) | CRO | At 2027-03-15 review | Any acceptance unsigned at review |
| Retained scenarios (gift-card fraud, cloud replica exposure) | Incident and loss records | CFO | Monthly | Any incident or new costed option |
