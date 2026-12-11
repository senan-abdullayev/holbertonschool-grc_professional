# Corvant Logistics (`corvant.local`) — 2028 Investment Proposal (`year2.md`)

**Prepared for:** CEO Marten Vos and the Board of Directors (per `P4-D04`, 2 December 2027)  
**Budget Ceiling:** €500,000 hard maximum (`P4-D04`, `2028_investment_options.csv`)  
**Evidence & Baseline Basis:** Run `RUN-2027-7BC30EF4` (`approved-cut fallback`, SHA-256 `7bc30ef44240debf847c426c2108bd8e2ec49a28bb50f209e0d96e27ebd12a62`), `events.txt`, `metrics.csv`, `values.csv`, `board-pack.md`, exports `EVR-P4-0001.csv`–`EVR-P4-0005.csv`, P4 pack `P4-D01`–`P4-D04` & `2028_investment_options.csv`, and `cut.md` (€760,000 year-one ceiling), `rights.md`, and `raci.csv`.

---

## 1. Strategic Basis & Residual Risk Prioritisation

The eight candidate initiatives in `2028_investment_options.csv` total €875,000, exceeding the €500,000 2028 ceiling by €375,000. Unlike Year One under `cut.md` (€760,000), 2028 initiative costs come from `2028_investment_options.csv` rather than assuming P1 costs are unchanged.

Prioritisation follows evidenced 2027 residual risk rather than reacting solely to supplier event `COR-2027-ARK-01` (`EV-2027-001` on 17 October 2027; `P4-D02`):

* **Tested recovery failure (`MET-05`):** Only `6/9` (`66.67%`) restore tests passed (`RESTORE-07`–`RESTORE-09` failed on `SYS-07`–`SYS-09`) despite `30/30` (`100.00%`) backup job success (`MET-04`, `EVR-P4-0004.csv`).
* **Weak phishing reporting & warehouse exposure (`MET-06`, `EV-2027-002`, `EV-2027-004`, `COR-2027-ARK-01`):** Phishing reporting was `13.57%` (`38/280`) overall and `8.00%` (`8/100`) in Warehouse (`EVR-P4-0005.csv`), alongside delayed shared warehouse attribution (`EV-2027-002`) and Arkwell warehouse integration dependencies (`P4-D02`, `EVR-P4-0001.csv`).
* **Incomplete access reviews (`MET-03`):** Only `6/9` (`66.67%`) review-required systems completed 2027 reviews (`SYS-03` [critical], `SYS-06` [standard], and `SYS-09` [standard] show `no review recorded in period`; `EVR-P4-0003.csv`).
* **Patch compliance & scope exclusions (`MET-01`, `MET-02`, `EV-2027-003`):** December 2027 in-scope patch compliance fell to `74.29%` (`26/35`; full-year `84.52%` [`355/420`]) and `5/40` (`12.50%`) inventoried assets were excluded monthly under `out_of_scope_exception` (`EVR-P4-0002.csv`, `EVR-P4-0001.csv`).

---

## 2. Remediating Risk vs. Buying Information or Assurance

Remediating a control gap changes system, access, recovery, or reporting behaviour so exposure is reduced; buying information or assurance verifies completeness, accuracy, or test conditions without itself fixing an underlying control defect.

In this proposal:

* **Control remediation / strengthening:** `Y28-01` (*Supplier access attestations*, €105,000), `Y28-02` (*Warehouse named device resilience*, €120,000, depends on `Y28-01`), `Y28-04` (*Recovery exercise programme*, €125,000), and `Y28-06` (*Behaviour-level reporting campaign*, €60,000) directly strengthen control execution, recovery readiness, warehouse resilience, or user reporting.
* **Assurance / information:** `Y28-05` (*Independent metrics assurance*, €85,000) improves confidence in metric integrity and auditability (such as denominator/scope reconciliation), but does not by itself patch endpoints (`MET-01`), complete unrecorded access reviews (`MET-03`), or repair failed restores (`MET-05`).

---

## 3. Proposed 2028 Funded Package & Itemised Costs (€495,000 Total)

### Funded Remediation Items (Subtotal: €410,000)

* **`Y28-01` — Supplier access attestations (€105,000; no prerequisite):** Enforces formal supplier access attestations and dependency verification across third-party access paths (including Arkwell-related supplier access context; `P4-D02`). Intended measure: supports supplier governance oversight alongside `MET-03` access review accountability (`EVR-P4-0003.csv`) and `EV-2027-001` (`EVR-P4-0001.csv`).
* **`Y28-02` — Warehouse named device resilience (€120,000; depends on `Y28-01`):** Strengthens named-device and warehouse operational resilience where shared warehouse attribution was delayed (`EV-2027-002`) and warehouse integration dependencies exist (`P4-D02`). Intended measure: improves operational resilience tied to `MET-06` warehouse reporting (`8.00%` [`8/100`] in `EVR-P4-0005.csv`) and `MET-05` recovery readiness (`EVR-P4-0004.csv`).
* **`Y28-04` — Recovery exercise programme (€125,000; no prerequisite):** Expands structured restore validation and recovery testing across systems where `3/9` (`66.67%` pass rate) restore tests failed (`RESTORE-07`–`RESTORE-09` on `SYS-07`–`SYS-09`; `EVR-P4-0004.csv`). Intended measure: raises `MET-05` (*Restore validation success*) above the `<80.0%` alert threshold toward the `>=90.0%` target.
* **`Y28-06` — Behaviour-level reporting campaign (€60,000; no prerequisite):** Targets phishing reporting behaviour across staff cohorts—especially Warehouse (`8/100` = `8.00%` vs. `10/60` = `16.67%` in Drivers, IT, and Office; `EVR-P4-0005.csv`). Intended measure: raises `MET-06` (*Phishing reporting ratio*) from `13.57%` (`38/280`) toward the `>=50.0%` target above the `<25.0%` alert threshold.

### Funded Assurance / Information Item (Subtotal: €85,000)

* **`Y28-05` — Independent metrics assurance (€85,000; no prerequisite):** Provides independent assurance over metric definitions, population reconciliation, and reporting accuracy (`P4-D01`, `P4-D04`, `metrics.csv`, `values.csv`). Intended measure: strengthens auditability across `MET-01`–`MET-06`.

### Cost Summary & Unverified Cost Check

* **Remediation subtotal:** €410,000
* **Assurance / information subtotal:** €85,000
* **Total proposed 2028 spend:** **€495,000** (hard ceiling: €500,000; unallocated headroom within ceiling: €5,000)
* **Unverified costs:** Candidate initiative prices in `2028_investment_options.csv` (`Y28-01` through `Y28-08`) are fixed as listed; any downstream remediation work on `SYS-07`–`SYS-09` beyond `Y28-04` or any unpriced operational follow-up costs not shown in `2028_investment_options.csv` are **unverified** unless priced separately.

---

## 4. Dependency & Sequencing Decisions

Implementation depends on two sequencing constraints:

1. **Prerequisite dependency on `Y28-01`:** `Y28-02` (*Warehouse named device resilience*, €120,000) depends on `Y28-01` (*Supplier access attestations*, €105,000) (`2028_investment_options.csv`). Funding `Y28-02` without `Y28-01` is invalid; both are funded here in sequence (`Y28-01` before `Y28-02`), while `Y28-07` (€100,000) and `Y28-08` (€145,000) also depend on `Y28-01` and are deferred due to budget limits.
2. **Budget trade-off against `Y28-03`:** Funding `Y28-01` (€105,000) + `Y28-02` (€120,000) + `Y28-04` (€125,000) + `Y28-06` (€60,000) + `Y28-05` (€85,000) = €495,000 leaves insufficient budget within €500,000 to also fund `Y28-03` (*Patch scope completeness programme*, €135,000).

---

## 5. Deferred Initiatives, Owners, Exposure & Threshold Breach Actions

Per `2028_investment_options.csv`, `P4-D03`, `rights.md`, and `raci.csv`:

* **`Y28-03` — Patch scope completeness programme (€135,000; deferred)**
  * **Owner:** IT Director Paolo Ricci (implementation) and Head of IS Nadia Hartmann (metrics & exception reporting) (`P4-D03`).
  * **Resulting exposure:** `5/40` (`12.50%`) inventoried assets remain outside monthly patch scope under `out_of_scope_exception` (`MET-02` = `87.50%` vs. `<90.0%` alert) and December in-scope compliance stands at `74.29%` (`26/35`; `MET-01` < `<85.0%` alert) (`EVR-P4-0002.csv`).
  * **If a threshold crosses before next review:** Paolo Ricci and Nadia Hartmann must audit existing `out_of_scope_exception` items, prioritize patching on exposed in-scope systems, and escalate material unpatched exposure to CEO Marten Vos (`P4-D03`).
* **`Y28-07` — Operations incident simulation (€100,000; depends on `Y28-01`; deferred)**
  * **Owner:** Head of IS Nadia Hartmann / Security Office and operational/incident leads under `P4-D03`, `rights.md`, and `raci.csv` (with General Counsel Ana Ferreira for customer incident notice workflow where applicable).
  * **Resulting exposure:** Operational incident playbooks and cross-functional response drills receive less formal simulation testing in 2028 despite active supplier/incident events (`EV-2027-001` in `EVR-P4-0001.csv`, `P4-D02`).
  * **If a threshold crosses before next review:** Escalate incident/response gaps to Nadia Hartmann and Marten Vos, run targeted tabletop reviews under existing governance, and document any residual risk acceptance (`P4-D03`).
* **`Y28-08` — Continuous role entitlement monitoring (€145,000; depends on `Y28-01`; deferred)**
  * **Owner:** Head of IS Nadia Hartmann / Security Office and access/identity owners under `P4-D03`, `rights.md`, and `raci.csv`.
  * **Resulting exposure:** Continuous automated role-entitlement monitoring is not funded in 2028, leaving `MET-03` (`66.67%` [`6/9`] access review completion; `SYS-03`, `SYS-06`, `SYS-09` unreviewed in `EVR-P4-0003.csv`) and `EV-2027-002` warehouse attribution gaps reliant on manual reviews and remediation.
  * **If a threshold crosses before next review:** Enforce access review completion on unreviewed systems (`SYS-03`, `SYS-06`, `SYS-09`), restrict/review unattributed or privileged access under existing authority, and escalate exceptions to Marten Vos (`P4-D03`).

---

## 6. Board Decision Table

| Option ID | Initiative | Cost (€) | Decision | Accountable Owner / Next Step (`P4-D03`) |
| :--- | :--- | ---: | :--- | :--- |
| `Y28-01` | Supplier access attestations | 105,000 | **Approve** | Head of IS Nadia Hartmann & Security Office (with Paolo Ricci / Jonas Becker as needed); prerequisite for `Y28-02` |
| `Y28-02` | Warehouse named device resilience | 120,000 | **Approve** | IT Director Paolo Ricci & COO Jonas Becker (executed after `Y28-01`) |
| `Y28-04` | Recovery exercise programme | 125,000 | **Approve** | IT Director Paolo Ricci (addressing `66.67%` [`6/9`] restore pass rate in `EVR-P4-0004.csv`) |
| `Y28-06` | Behaviour-level reporting campaign | 60,000 | **Approve** | Security Office & COO Jonas Becker (targeting `13.57%` overall / `8.00%` Warehouse reporting in `EVR-P4-0005.csv`) |
| `Y28-05` | Independent metrics assurance | 85,000 | **Approve** | Head of IS Nadia Hartmann (verifying `MET-01`–`MET-06` definitions, scope, and evidence reconciliation) |
| `Y28-03` | Patch scope completeness programme | 135,000 | **Defer with owner** | Paolo Ricci & Nadia Hartmann; document risk acceptance and audit `5/40` monthly exclusions (`EVR-P4-0002.csv`) |
| `Y28-07` | Operations incident simulation | 100,000 | **Defer with owner** | Nadia Hartmann & Security Office (with Ana Ferreira / Marten Vos for escalation); execute tabletop checks within existing budget |
| `Y28-08` | Continuous role entitlement monitoring | 145,000 | **Defer with owner** | Nadia Hartmann & Security Office; close `SYS-03`, `SYS-06`, `SYS-09` review gaps (`EVR-P4-0003.csv`) and record risk acceptance |
| — | Missing patch exclusion IDs (`EVR-P4-0002.csv`) & RTO/RPO times (`EVR-P4-0004.csv`) | Unverified | **Request more evidence** | Paolo Ricci & Nadia Hartmann to supply excluded asset IDs, exception expiry dates, and restore RTO/RPO timing evidence |
