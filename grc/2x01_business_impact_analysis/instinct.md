# First Instinct: Longest Tolerable Outage

**Status: UNVERIFIED.** Every figure below is a first-instinct estimate made before opening any Oriana record, export, CMDB entry, or the service desk portal. None of it is evidence. The figures are hypotheses to be tested in later tasks.

## 1. Initial estimates (unverified)

"Tolerable disruption" here means my guess at how long the process could be down before the consequences become severe, which is a rough proxy for MTPD. It is not an RTO, and it is not a measured recovery time.

| Process | Initial estimate of longest tolerable outage | Confidence | Reasoning (instinct only) |
|---|---|---|---|
| Store payments (card / terminal) | About 2-4 hours in trading hours, if stores can fall back to offline card capture. About 30-60 minutes if they cannot. | Low | Card payment is the main way stores take money. Without a fallback, queues form and sales are abandoned quickly. |
| Gift cards | About 4-8 hours | Very low | Gift-card sales and redemptions are a smaller share of transactions, and customers can often pay another way. I suspect a hidden dependency on a separate authorizer. If so, this could be much worse than my guess. |
| Loyalty | About 24-72 hours | Low | Points can be recorded later and credited retrospectively, so the loss is mostly goodwill and promotion accuracy, not lost sales. |
| Click-and-collect | About 4-12 hours | Low | Orders can queue and customers can be told to wait. Harm grows with collection slots and peak-day promises. It also depends on payment capture and stock sync. |

My instinct says these processes are **not** all critical within one hour. I expect a spread of tolerances, with store payments the tightest and loyalty the loosest. That is only an expectation, and I will not treat it as a finding.

## 2. Assumptions

1. Trading hours are normal, and the outage is of the **central payment platform**, not a single store.
2. Stores have some manual or offline fallback, but I do not know whether it is enabled, tested, or limited in value.
3. Gift-card authorization may depend on a component that is not on the documented process map.
4. Loss grows over time and is not constant. The first hour is likely cheap, and later hours get progressively more expensive.
5. Peak trading raises both the cost per hour and the customer tolerance threshold.
6. The documented offline settings and the vendor default may not match the live configuration.
7. Backup success is assumed **not** to prove recovery.
8. I have not seen the asset register, revenue figures, CMDB, incident history, or any store data.

## 3. What would disprove these estimates

| Estimate | Evidence that would disprove it |
|---|---|
| Store payments tolerate 2-4 hours | Per-store offline settings show offline mode **disabled** at many stores. The witnessed walkthrough shows sales stop at once. Terminal connection logs show hard dependencies on the central backend. |
| Gift cards tolerate 4-8 hours | Gift-card authorizations are handled by an on-site authorizer that depends on the central platform. Gift-card volume at peak is large. Terminal logs show an undocumented gift-card service. |
| Loyalty tolerates 24-72 hours | Loyalty is called synchronously during checkout and blocks the sale. Promotions or contractual commitments make delay costly. |
| Click-and-collect tolerates 4-12 hours | Collection slots and contractual delivery promises expire sooner. Order payment capture fails hard when the platform is down. Recorded revenue per hour is larger than assumed. |
| "Not everything is critical in 1 hour" | Time-dependent loss data, such as revenue per hour, shows steep loss inside the first hour for most processes, or a regulatory or contractual deadline applies. |
| All estimates, generally | A timed end-to-end restore shows recovery takes much longer than the tolerance, which means the tolerance is moot. Incident history shows prior outages with consequences different from my guess. |

I would revise the estimates if the evidence contradicts them. I will not defend a first guess against evidence.

## 4. Who must decide the business tolerance

The business owner decides the tolerance, not IT.

- **Business process owners** (for example the operations director for stores, the e-commerce owner for click-and-collect, the marketing or loyalty owner, and the finance owner for gift-card liability) state how long each process can be down and what the consequences are.
- **Executive or risk committee (the CRO's governance route)** formally approves the recovery objectives (MTPD, RTO, RPO, minimum service) and any risk acceptance. A proposal from me is only proposed until an authorized person approves it.
- **IT / service desk** supplies capability facts only: measured restore durations, technical dependencies, and what is feasible. These do not set business tolerance.

A measured IT restore time is not a business requirement. The business must say what it needs, and IT then shows whether it can meet that.

In this exercise, I (the cyber risk analyst) only propose. The operations director's claim that "everything is critical within an hour" is an assertion by an interested party. I will test it against recorded evidence and not accept or reject it by instinct.

## 5. Next steps

1. Gather the evidence (terminal connections, per-store offline settings, gift-card authorizations, timed restores).
2. Compare the evidence with these estimates and record where they differ.
3. Interview the owners without leading them to a preselected answer.
4. Take the proposed objectives to the correct approver.
