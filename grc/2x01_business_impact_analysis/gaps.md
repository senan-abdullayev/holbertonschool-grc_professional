# Capability Gaps Brief: How Long Can Stores Sell?

**To:** Operations Director, Oriana Retail Group
**From:** Cyber risk analyst
**Status:** Findings are observed facts. The recommendations are proposals and need approval by the owners named below.

## 1. Summary

You told us every process is critical within one hour. The evidence supports part of that for card sales in stores. It does not support it for every process, and it shows three gaps we should fix before peak trading.

1. **Recovery is slower than the business needs.** The one timed restore of the central payment database took **260 minutes**. The proposed business RTO for store payments is **120 minutes**.
2. **Offline selling is not available everywhere.** 5 of 20 stores have offline mode disabled, and the cap where it is enabled is EUR 120 per transaction.
3. **Gift cards depend on a server that is not on the process map.** All 20 stores authorise gift cards through the on-site server `ORI-GIFT-ONPREM`.

## 2. Measured restore against the required RTO

| Item | Value | Evidence |
|---|---|---|
| Measured full-database restore | 260 minutes (08:00 to 12:20 UTC, 2026-10-08, successful) | EVR-P2-0005 |
| Earlier assumption | 120-minute RTO from a slide; tabletop only, never validated | D11 |
| Backup jobs | 12 of 12 successful; 0 verified end-to-end restores | EVR-P2-0004 |
| Proposed business RTO, store payments | 120 minutes | objectives.csv |
| Proposed business RTO, e-commerce / click-and-collect | 180 / 240 minutes | objectives.csv |

**Gap against the measured restore:**

| Process | Proposed RTO (min) | Measured restore (min) | Shortfall (min) |
|---|---|---|---|
| store_payments | 120 | 260 | 140 |
| ecommerce | 180 | 260 | 80 |
| click_collect | 240 | 260 | 20 |

- The 260 minutes is what IT achieved in one test. It is **not** a business requirement, and the RTOs above were set from business tolerance, not copied from the test.
- It is one run. We cannot say how much it varies, so the real figure could be better or worse.
- The modelled loss for store payments is EUR 13,728 at 4 hours and EUR 64,896 at 8 hours in peak (impact.csv). Off-peak, the same figures are EUR 5,280 and EUR 24,960. These are finance-plan estimates that Finance still has to validate.
- **RPO gap (indicative):** backups run once a day at 03:00 UTC in the supplied job report. The proposed RPO for store payments is 15 minutes. If that report is right, up to a day of transactions could be lost. EVR-P2-0004 shows dates only, so the time of day comes from the pack and should be confirmed.
- The supplier's support promise (2 hours to respond, 8 hours to fix remotely, D05) is a promise, not measured recovery capability.

## 3. Offline transaction cap

| Item | Value | Evidence |
|---|---|---|
| Stores with offline mode enabled | 15 of 20 | EVR-P2-0002 |
| Stores with offline mode disabled | 5 of 20: STORE-04, 08, 12, 16, 20 | EVR-P2-0002 |
| Per-transaction cap where enabled | EUR 120 | EVR-P2-0002 |
| Vendor statement | Offline enabled globally; live settings disagree | live per-store view, not the vendor template |

What this means:
- At the 5 disabled stores, card sales stop when the central platform is unreachable, unless a manual process exists. None is documented in the pack.
- At the other 15 stores, only purchases up to EUR 120 can proceed offline. Larger baskets cannot.
- We do not know what share of sales fall under EUR 120. Without it, the residual sales percentage is unsupported, so the modelled service fractions in impact.csv are not validated for store payments.
- A witnessed offline walkthrough has **not** been performed, so we have not seen offline mode work at any store.

## 4. Gift-card hidden dependency

- Gift-card authorisations from all 20 stores go to the on-site authorizer `ORI-GIFT-ONPREM`: 140 sessions in the connection log (EVR-P2-0001) and 180 authorisations totalling EUR 11,150 (EVR-P2-0003).
- The process documentation describes the on-site service only in passing (D02), and the loyalty owner first called gift cards "part of the payment gateway" (D08). It is a separate dependency.
- **Unknown:** whether the gift-card server itself needs the central payment platform. The export shows terminal-to-server connections only, so we do not know what happens to gift-card redemptions in a central outage.
- It is also not covered by any restore test. We have no recovery time for it.

## 5. Recovery options

| Option | What it does | Closes which gap | Owner | Cost / effort |
|---|---|---|---|---|
| **A. Enable offline mode at the 5 disabled stores** (with the same EUR 120 cap, or a cap the business chooses) | Lets those stores keep selling small transactions during an outage | Offline coverage (section 3) | Store operations (Operations Director) with the payment platform owner | Not in the pack; needs an IT quote |
| **B. Shorten and re-test the database restore** (rehearse, tune, add a standby copy if justified) with a target of 120 minutes or better, and increase backup frequency toward the 15-minute RPO | Reduces recovery time and potential data loss | Restore gap and RPO gap (section 2) | IT infrastructure / backup owner | Not in the pack; needs an IT quote |
| **C. Map and test the gift-card authorizer** (confirm its dependencies, add it to the recovery plan and restore order, and define a manual redemption limit) | Removes the hidden dependency | Gift-card dependency (section 4) | Finance (gift-card liability) with IT | Not in the pack |
| **D. Accept the risk for some processes** (for example loyalty, payroll) | Focuses effort on store payments, where loss is highest | Priority | Business owners; approved by the executive risk committee | None |

Costs are not in the pack, so no figures are given.

## 6. Proposed sequence

1. **Now to week 2:** run the witnessed offline walkthrough and a gift-card check. These are cheap and show what is really happening. Owners: Operations Director and IT service desk.
2. **Weeks 1-4:** Finance validates the loss figures and the share of sales under EUR 120. This sets how much the offline cap is worth.
3. **Weeks 2-6:** Option A at the 5 stores, if the business accepts the cap and risk. It is the fastest improvement and does not depend on the restore.
4. **Weeks 3-8:** Option C (gift-card mapping and test) and Option B (restore tuning and a second timed restore).
5. **Week 9 onward:** compare the second restore result with the RTO and have the executive risk committee approve the final objectives or accept the residual risk formally.
6. **Before peak (12 weeks):** freeze changes and confirm the plan.

## 7. What would change this recommendation

- A second timed restore at or under 120 minutes, which would drop the restore gap and shrink Option B.
- A walkthrough showing offline mode works at the 15 enabled stores, or fails, which changes how much to rely on the cap.
- Evidence that most sales are under EUR 120, which makes Option A more valuable.
- Evidence that the gift-card server runs independently of the central platform, which lowers its urgency, or that it fails with it, which raises it.
- Finance changing the revenue-per-hour or service-fraction estimates.
- Recorded loss data showing real damage inside the first hour for some processes, which would support your one-hour claim for those processes.
- Pay-run dates, which determine payroll's real tolerance.
- A change to the peak date or to which stores are in peak.

## 8. Decisions needed

| Decision | Who decides |
|---|---|
| Accept or change the proposed MTPD, RTO and RPO | Process owners, approved by the executive risk committee |
| Enable offline mode at the 5 stores and set the cap | Operations Director |
| Fund restore tuning and a second timed test | IT infrastructure owner and Finance |
| Accept any remaining risk | Executive risk committee |

**Evidence referenced:** EVR-P2-0001 (connections, 420 rows), EVR-P2-0002 (offline settings), EVR-P2-0003 (gift-card authorisations), EVR-P2-0004 (backup jobs), EVR-P2-0005 (timed restore). Documents D02, D05, D08, D11. Supplied pack files impact.csv and objectives.csv.
