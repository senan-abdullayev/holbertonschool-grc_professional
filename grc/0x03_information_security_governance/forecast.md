# Year-One Programme Forecast (`corvant.local`)

## Purpose and Scope
This forecast records expected 2027 outcomes **before** running the Year-One simulation or inspecting 2027 portal evidence. It is anchored to our prior governance baseline (`cut.md`, `rights.md`, and `raci.csv`) and states expectations, testable observations, evidence systems, confounders, third-party exposure predictions, and reconsideration ownership without rewriting prior decisions.

---

## 1. Three Material Year-One Decisions and Testable Predictions

### Decision 1: `[INIT-ID from P1 cut.md — e.g., Patch / Vulnerability Remediation Initiative]` — Status: `[Funded / Deferred in P1 cut.md]`
* **Expected Control or Process Outcome:** If funded, patch coverage across eligible systems improves over the year; if deferred or constrained under the €760,000 year-one ceiling, unpatched exposure persists in targeted or excluded populations.
* **Event or Observation That Could Test This:** Monthly patch compliance rates, eligible vs. excluded system counts, or vulnerability-linked incidents/events during 2027.
* **System Holding Evidence:** Monitoring module (`EVR-P4-NNNN` patch compliance exports) and service desk records (incidents/tickets by system and date).

### Decision 2: `[INIT-ID from P1 cut.md — e.g., Access Review / Identity Governance Initiative]` — Status: `[Funded / Deferred in P1 cut.md]`
* **Expected Control or Process Outcome:** If funded, periodic access reviews occur on schedule with clear system coverage; if deferred or partially scoped, stale or broad privileges and unreviewed systems remain visible.
* **Event or Observation That Could Test This:** Access review dates and completion by system (including systems with no review recorded), or privilege/access-related incidents and service desk tickets.
* **System Holding Evidence:** Service desk records (access reviews, incidents, and tickets by system and date) and Active Directory (end-of-2027 accounts and groups).

### Decision 3: `[INIT-ID from P1 cut.md — e.g., Backup / Restore Testing or Phishing / Culture Initiative]` — Status: `[Funded / Deferred in P1 cut.md]`
* **Expected Control or Process Outcome:** If funded, backup restore verification or targeted phishing/reporting controls operate on tested populations; if deferred, backup job success may mask untested/failed restores or phishing/reporting gaps may persist.
* **Event or Observation That Could Test This:** 2027 backup restore-test outcomes alongside backup job logs, or 2027 phishing campaign click/report rates and related security incidents.
* **System Holding Evidence:** Backup console (jobs and restore tests), phishing module (2027 campaigns), and service desk records.

---

## 2. Potential Confounders
* **Patch / Incident Confounder:** A change in monitored system scope (including or excluding systems from the denominator) or an unrelated operational change can alter compliance percentages or incident counts even without the initiative's intended effect.
* **Access Review Confounder:** Directory cleanup, account churn, or system decommissioning during 2027 can change review counts or apparent access risk independently of the access-review initiative itself.
* **Backup / Phishing Confounder:** Campaign difficulty shifts, population denominator changes, or backup job volume shifts without corresponding restore tests can make outcomes look better or worse than the underlying control actually performed.

---

## 3. Third-Party Exposure Prediction (Post-Arkwell Automation Breach)
* **Verified Fact vs. Prediction:** As of writing this pre-run forecast, supplier Arkwell Automation experienced a breach in October 2027 (per the P4 pack), and no 2027 Year-One portal evidence has been examined yet. **Prediction:** If Corvant relies on third-party/supplier integrations or shared/vendor access pathways where review or oversight was deferred or lightly governed in Year One, 2027 service desk or monitoring evidence may show elevated vendor-related tickets, access/account anomalies, or heightened scrutiny of supplier dependencies—though an Arkwell breach does not automatically prove direct compromise of `corvant.local` without matching 2027 evidence.

---

## 4. Reconsideration Owner Under P2 `rights.md`
* **Decision Owner:** `[Exact Accountable / Escalation Role from P2 rights.md for material residual risk / governance decisions]` (working with `Head of Information Security (Nadia Hartmann)` and P3 `raci.csv` owners).
* **When Reconsideration Is Triggered:** When 2027 evidence shows material residual exposure—such as unreviewed systems, failed or missing restore tests, persistent patch gaps, or supplier-related exposure—exceeding acceptable risk tolerance ahead of the December 2027 board review and 2028 (€500,000) allocation.
