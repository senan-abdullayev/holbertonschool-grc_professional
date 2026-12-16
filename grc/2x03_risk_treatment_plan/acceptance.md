# Oriana Retail Group: Risk Acceptance Memos

**Prepared by:** Cyber risk analyst, for the CRO (methodology owner, D03)
**Decision basis:** D02 (budget and authority), D03 (delegation of risk acceptance), D06 (operations director challenge), plan.md, value.csv, P3 ranges.csv

## 1. Status summary

| Memo | Retained material risk | Residual range (EUR/yr) | Accountable authority | Status |
|---|---|---|---|---|
| A1 | Payment outage during peak | 452,614 to 2,049,019 | CFO | **PENDING** |
| A2 | Gift-card fraud | 360,984 to 2,163,725 | CFO | **PENDING** |
| A3 | Cloud replica exposure | 474,397 to 2,412,395 | CFO | **PENDING** |
| A4 | Warehouse and store ransomware | 0 to 197,405 | Warehouse service executive | **PENDING** |
| A5 | Loyalty credential abuse | 0 to 104,781 | Loyalty service executive | **PENDING** |

**No acceptance has been approved.** I found no acceptance record from any delegated approver:
- The portal in this phase offers only MFA evidence and the MFA change (EVR-P4-0001, EVR-P4-0002, RFC-P4-0001 to RFC-P4-0003). None of these is a risk acceptance.
- The pack contains no signed acceptance.

Every memo is therefore **pending** until the named authority acts.

## 2. Rules applied

1. **Who accepts (D03):** service executives accept within their delegated tier, the CFO approves major financial exposures, and the committee approves appetite breaches. The CRO owns the method and must be informed of appetite exceptions (D02). The CRO does not accept risk.
2. **What does not count as approval (D02):** a service owner who lacks the delegation tier cannot accept a material residual risk by signing a memo. An operational sign-off outside the tier is recorded as an opinion, not an approval.
3. **What each acceptance needs (D03):** named expiry, assumptions, treatment owner and reconsideration trigger.
4. **Materiality threshold (my assumption):** D03 sets no euro threshold for a "major financial exposure". I have treated any risk whose modelled high end exceeds **EUR 1,000,000 a year** as major, so it goes to the CFO. The CRO, as method owner, must confirm or replace this threshold.
5. **Appetite:** the pack contains no risk-appetite statement, so I cannot say which risks breach appetite. Committee approval is shown as conditional: it applies if the CFO or CRO rules the risk outside appetite.
6. **Ranges** are P3 annual loss ranges adjusted for the funded treatments in plan.md. They are modelled, not observed. Insurance is not credited, because the quote (D04) is unbound.

## 3. Memos

### A1. Payment outage during peak

| Field | Entry |
|---|---|
| Risk and scenario | Central payment platform or database outage during peak trading (P3 `payment_outage`) |
| Residual range | **EUR 452,614 to 2,049,019 a year** with T04 complete. Falls to EUR 294,199 to 1,331,863 after T02 completes. Before treatment: EUR 587,811 to 2,661,064 |
| Residual status | **PENDING**: CFO has not acted |
| Why treatment was deferred | T02 (payment failover, 84 days) completes after peak (D05). T09 (POS renewal, EUR 137,000, 98 days) is deferred because it cannot finish before peak (D01) and its post-peak benefit is only EUR 47,072 to 213,098 |
| Accountable authority | **CFO** (major financial exposure, high end above EUR 1M). Committee if ruled outside appetite |
| Treatment owner | Payment service executive (T04, T02) |
| Assumptions | T04 is approved by 2026-12-21 and completes by 2027-02-08. Treatment percentages are synthetic case assumptions (D01). P2 measured a 260-minute restore against a 120-minute business RTO. 5 of 20 stores had offline mode disabled in P2 |
| Decision deadline | **2026-12-21**, so that T04 can still complete before peak |
| Expiry | **2027-03-31** (after peak and after T02 completion) |
| Review trigger | Any payment outage. T04 late beyond 2027-02-15. A timed restore longer than the business RTO. A change in P3 loss ranges |
| Evidence of approval | **None.** No CFO acceptance record exists |
| Objection on record | The operations director refuses to accept this residual (D06). The objection is legitimate: the exposure is large. But the director is not the delegated authority for a major financial exposure, so the refusal neither accepts nor removes the risk. It is routed to the CFO |

### A2. Gift-card fraud

| Field | Entry |
|---|---|
| Risk and scenario | Fraudulent gift-card authorisation or redemption (P3 `gift_card_fraud`), involving the on-site gift-card authorizer found in P2 |
| Residual range | **EUR 360,984 to 2,163,725 a year** (untreated) |
| Residual status | **PENDING**: CFO has not acted |
| Why treatment was deferred | No option among T01 to T10 addresses this scenario, so no treatment could be funded |
| Accountable authority | **CFO** (high end above EUR 1M). Committee if ruled outside appetite |
| Treatment owner | Finance service executive (gift-card liability), to obtain a costed option |
| Assumptions | The insurance payment-fraud sub-limit (EUR 400,000, D04) does not apply until a policy is bound. The EUR 71,000 contingency in plan.md is available for a first option |
| Decision deadline | 2026-12-21 |
| Expiry | 2027-03-31 |
| Review trigger | Any gift-card fraud incident. A costed treatment option. Insurance binding |
| Evidence of approval | **None** |

### A3. Cloud replica exposure

| Field | Entry |
|---|---|
| Risk and scenario | Exposure of data in a cloud replica (P3 `cloud_replica_exposure`) |
| Residual range | **EUR 474,397 to 2,412,395 a year** (untreated) |
| Residual status | **PENDING**: CFO has not acted |
| Why treatment was deferred | No option among T01 to T10 addresses this scenario |
| Accountable authority | **CFO** (high end above EUR 1M). Committee if ruled outside appetite |
| Treatment owner | CIO, to obtain a costed option |
| Assumptions | The quote excludes losses outside agreed scope (D04), so coverage is uncertain even after binding |
| Decision deadline | 2026-12-21 |
| Expiry | 2027-03-31 |
| Review trigger | Any exposure finding or incident. A costed option |
| Evidence of approval | **None** |

### A4. Warehouse and store ransomware

| Field | Entry |
|---|---|
| Risk and scenario | Ransomware spreading through warehouse or store networks (P3 `warehouse_ransomware`, used as a proxy for store networks) |
| Residual range | **EUR 0 to 197,405 a year** (untreated; low confidence; zero lower bound) |
| Residual status | **PENDING**: warehouse service executive has not acted |
| Why treatment was deferred | T08 (EUR 143,000, 63 days) and T06 (EUR 174,000, 112 days) both miss the pre-peak window. Their benefit rests on a low-confidence range. Together they would push spend above the EUR 600,000 ceiling |
| Accountable authority | **Warehouse service executive**, within delegation. Committee if ruled outside appetite |
| Treatment owner | Warehouse and store network service executives |
| Assumptions | Interim controls in plan.md apply: warehouse remote-access review, offline backup check, change freeze |
| Decision deadline | 2026-12-21 |
| Expiry | 2027-03-31 |
| Review trigger | Any ransomware event at Oriana or a peer. A higher-confidence loss estimate. Budget becoming available |
| Evidence of approval | **None** |

### A5. Loyalty credential abuse

| Field | Entry |
|---|---|
| Risk and scenario | Credential stuffing against loyalty accounts (P3 `loyalty_credential_abuse`) |
| Residual range | **EUR 0 to 104,781 a year** after funded T03 (low confidence) |
| Residual status | **PENDING**: loyalty service executive has not acted |
| Why treatment was deferred | T07 overlaps funded T03 in group AUTH-LO and adds only EUR 0 to 27,243. T10 has the lowest modelled value per euro (EUR 0 to 22,004) |
| Accountable authority | **Loyalty service executive**, within delegation |
| Treatment owner | Loyalty service executive (T03) |
| Assumptions | T03 completes by 2027-01-25 |
| Decision deadline | 2026-12-21 |
| Expiry | 2027-03-31 |
| Review trigger | A credential-stuffing incident. T03 late. Fraud losses above the modelled range |
| Evidence of approval | **None** |

## 4. Not included

- **Supplier incident** (EUR 0 to 224,929 after T05) is treated by funded T05, so it has no unfunded-treatment memo. Its residual is tracked in plan.md.
- **MFA-related identity risk** has no P3 euro range. T01 is funded and enforcement is verified (EVR-P4-0002).

## 5. Actions to close

| Action | Owner | By |
|---|---|---|
| Confirm the EUR 1M materiality threshold, or set another | CRO | 2026-12-18 |
| Sign or reject A1 to A3 | CFO | 2026-12-21 |
| Sign or reject A4 and A5 | Warehouse and loyalty service executives | 2026-12-21 |
| Decide whether any memo breaches appetite and refer it to the committee | CFO with CRO | 2026-12-21 |
| Record the operations director's objection against A1 and tell them of the CFO decision | CRO | 2026-12-21 |

If an approver does not act by the deadline, the status stays **pending**. The risk is still carried, but it is not accepted.
