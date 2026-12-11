# Hypothetical Programme Transfer — Identity & Access Governance Programme (`example-iam.local`)

**Disclaimer & Scope Note:** This document is a hypothetical method-transfer example for a fictional/unstated organisation (`example-iam.local` — Identity & Access Governance Programme). It does not reuse Corvant Logistics' (`corvant.local`) metric IDs, system exports, budgets, or regulatory scope, and it makes no claim of real-world or measured data from any organisation.

## Assumed Programme Scope

* **Example Programme:** Identity & Access Governance Programme (`example-iam.local`)
* **Assumed Scope:** All active human user accounts and non-human service/application identities registered in the example identity directory across production and staging environments during the review period, explicitly accounting for unreviewed, orphaned, or excluded identities so denominators are never silently trimmed.
* **Method Discipline:** Separates proactive control performance (**KPIs**) from early warning or risk exposure (**KRIs**), distinguishes missing/unrecorded items from zero, ties every measure to a concrete decision and accountable owner, and states expected data-quality limitations.

---

## Three KPI Definitions (Control Performance)

### KPI-1: Privileged Account Multi-Factor Authentication (MFA) Coverage
* **Objective / Exposure Addressed:** Verifies that privileged administrative accounts enforce phishing-resistant or strong MFA rather than single-factor authentication, reducing account-takeover exposure on high-privilege roles.
* **Population:** All active privileged accounts in the assumed identity directory scope during the review period (including service/break-glass accounts classified as privileged, reconciling directory totals against excluded accounts rather than dropping unverified accounts).
* **Numerator:** Count of active privileged accounts in scope with active MFA enrolled and verified by the cutoff date.
* **Denominator / Method:** Total count of active privileged accounts in scope during the review period; calculated as `(numerator / denominator) * 100`.
* **Review Period:** Monthly (with a calendar-month cutoff at `23:59:59Z` on the last day of each month).
* **Required Source:** Identity provider / privileged access management export (account status, privilege flag, MFA enrollment state, and last-verified timestamp).
* **Trigger / Threshold:** Target `>= 98.0%`; alert trigger if `< 95.0%` or if any privileged account lacks MFA without an active, time-bound exception.
* **Accountable Owner:** Identity & Access Governance Lead (not the board).
* **Decision Influenced:** If below threshold, require immediate MFA enforcement or temporary access suspension on non-compliant privileged accounts and review exception approvals.
* **Data-Quality Caveat:** Directory exports may lag behind recent role promotions or deprovisionings, and unenrolled accounts without a recent login should not be misclassified as inactive or zero-risk.

### KPI-2: Timely Joiner-Mover-Leaver (JML) Access Revocation Rate
* **Objective / Exposure Addressed:** Measures whether access for departed or role-changed personnel is revoked promptly within agreed service windows, limiting standing or stale access exposure.
* **Population:** All leaver and material role-transfer events recorded in HR/identity lifecycle logs during the review period across the assumed scope.
* **Numerator:** Count of qualifying leaver/transfer events where required access removals were completed and verified within the defined SLA window (for example, within 24 hours of separation or role change).
* **Denominator / Method:** Total count of qualifying leaver/transfer events in the review period; calculated as `(numerator / denominator) * 100`.
* **Review Period:** Monthly (with event-cutoff timestamp at the end of the review month).
* **Required Source:** HR lifecycle feed reconciled with identity provisioning/deprovisioning audit logs.
* **Trigger / Threshold:** Target `>= 95.0%`; alert trigger if `< 90.0%` or if any high-privilege leaver revocation breaches SLA.
* **Accountable Owner:** IAM Operations Manager.
* **Decision Influenced:** If below threshold, trigger manual access-revocation sweeps on affected systems, audit connector failures between HR and IAM, and adjust operational staffing/automation priorities.
* **Data-Quality Caveat:** Delayed HR termination entries can artificially inflate or distort turnaround times, and missing audit timestamps represent unverified records rather than compliant revocations.

### KPI-3: Periodic Access Recertification Completion Rate
* **Objective / Exposure Addressed:** Ensures system and entitlement owners periodically attest that user and service access remains necessary and appropriate, reducing privilege creep.
* **Population:** All in-scope applications/systems and entitlements scheduled for recertification in the review period, explicitly retaining overdue or unsubmitted reviews in the denominator.
* **Numerator:** Count of scheduled system/entitlement recertifications completed and signed off by designated reviewers before the period deadline.
* **Denominator / Method:** Total count of scheduled recertifications due in the review period; calculated as `(numerator / denominator) * 100`.
* **Review Period:** Quarterly (with quarter-end cutoff date).
* **Required Source:** Access governance / review workflow export (campaign ID, system/entitlement scope, assigned reviewer, completion status, and completion timestamp).
* **Trigger / Threshold:** Target `100.0%` for critical/high-risk systems and `>= 95.0%` overall; alert trigger if `< 90.0%` overall or any critical system review is incomplete.
* **Accountable Owner:** Access Governance & Compliance Lead.
* **Decision Influenced:** If below threshold, enforce default-deny or access-review escalation on unreviewed entitlements and reassign stale reviewer queues.
* **Data-Quality Caveat:** A high count of individual approval clicks can mask incomplete system coverage or rubber-stamping when reviewer assignments lack up-to-date entitlement context.

---

## One KRI Definition (Risk Exposure / Early Warning)

### KRI-1: Unattributed or Shared Service/Generic Account Activity Rate
* **Objective / Exposure Addressed:** Serves as an early-warning indicator of auditability and accountability risk where shared, generic, or non-person accounts perform actions without clear individual attribution.
* **Population:** All active shared, generic, or service accounts within the assumed identity scope during the review period (including accounts with missing owner metadata).
* **Numerator:** Count of active shared/generic/service accounts in scope that exhibit interactive or unattributed session/change activity without a documented individual responsible owner or ticket reference.
* **Denominator / Method:** Total count of active shared/generic/service accounts in scope during the review period; calculated as `(numerator / denominator) * 100`.
* **Review Period:** Monthly (with month-end cutoff).
* **Required Source:** Identity directory inventory combined with authentication/session logs and service/change ticket references.
* **Trigger / Threshold:** Target `0.0%` unattributed interactive activity; alert trigger if `> 2.0%` of shared/service accounts show unattributed activity or if any account lacks a named owner.
* **Accountable Owner:** Security Operations & IAM Engineering Lead.
* **Decision Influenced:** If above threshold, mandate named-account migration or compensating session/ticket controls, restrict interactive logins on shared accounts, and escalate systemic gaps to executive leadership.
* **Data-Quality Caveat:** Log retention gaps or clock skew across systems can make records appear "unobserved" rather than zero-activity, so missing logs must be flagged as a telemetry gap rather than a clean reading.

---

## Transfer Quiz Answers

1. **Why use a clearly labelled hypothetical programme and state its assumed scope when transferring the method?**
   * A method transfer adapts the *structure* of KPI/KRI governance (populations, numerators/denominators, cutoffs, thresholds, owners, decisions, and limitations) without importing another organisation's specific systems, budgets, incident history, or regulatory mandates, and without inventing empirical data for an unstated organisation.
2. **How should KPIs and KRIs be distinguished in a transferred catalogue?**
   * **KPIs** measure how well a control or operational process is performing against an expected standard (such as privileged MFA coverage, timely JML revocation, or recertification completion), whereas **KRIs** act as early-warning risk indicators highlighting exposure or accountability blind spots (such as unattributed activity on shared/generic accounts).
3. **How are missing records and population exclusions handled so metrics remain honest?**
   * Every metric defines an explicit population and denominator, retains unreviewed/overdue/failed items in the denominator rather than silently trimming them, and distinguishes missing or unrecorded telemetry ("not observed / missing record") from a verified zero.
4. **Why must every metric link to an accountable operational owner and a concrete decision?**
   * Metrics without a named operational owner and pre-defined threshold action become passive reporting; assigning a realistic owner (rather than treating the board as a day-to-day control operator) ensures threshold breaches trigger concrete remediation, escalation, or formal risk acceptance.
