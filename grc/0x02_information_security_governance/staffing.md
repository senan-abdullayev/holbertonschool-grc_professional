# Security Office Staffing, Workload, and Outsourcing Plan (`corvant.local`)

## 1. Baseline Capacity and Unassigned Work

Corvant Logistics has a baseline headcount of **1,055** across **Warehouse** (**480**), **Drivers** (**320**), **Office** (**190**), and **IT** (**65**), averaging **57** helpdesk tickets per week and **24** reporting events in the last quarter[cite: 19]. Under `D02`, CFO Clara Lindgren set an annual incremental Security Office budget envelope of **€365,000** for loaded employment and recurring external support combined, with the existing Head of Information Security (`Head of IS`) salary funded separately, while `D08` sets a planning assumption of **1,350** productive case hours per full-time position per year after leave, meetings, and training.

The table below separates internal capacity already available from work currently unassigned or constrained:

| Function / Area | Current Capacity & Internal Effort | Unassigned / Constraint Gap | Evidence Reference |
| :--- | :--- | :--- | :--- |
| Security leadership | Head of IS (`Nadia Hartmann`) with partial planning time; salary funded separately | Needs formal escalation and monitoring authority rather than informal coordination alone | `D01` (P3-D01), `D02` (P3-D02), `D05` (P3-D05), `D09` (P3-D09) |
| Governance, risk & RACI | Partial planning/ad-hoc oversight; P2 governance decision rights already enforced in VM | No dedicated risk/evidence register or RACI stewardship owner; must not act as its own third-line auditor | `D01` (P3-D01), `D09` (P3-D09), `raci_activities.csv` |
| Access & identity governance | IT service desk handles ad-hoc requests; warehouse scanner remediation replaced shared accounts with named shift accounts (`whop-01-s1`–`whop-06-s3`) | No dedicated risk review owner for privileged access or supplier entitlements; IT reports ticket backlogs | `D01` (P3-D01), `D06` (P3-D06), `D07` (P3-D07), `EVR-P3-0006`–`0009` |
| Incident response & escalation | Duty manager rotation; vendor quotes provide business-hours queue monitoring or 24/7 triage and duty response | Weekend incident coverage relies partially on external support; no dedicated in-house Incident Response Coordinator yet; vendors exclude enterprise risk acceptance | `D01` (P3-D01), `D03` (P3-D03), `D04` (P3-D04), `D08` (P3-D08) |
| Security culture & measurement | HR learning admin tracks course completion (98% on training dashboard) | Measures course completion rather than changed behaviour across Warehouse, Drivers, Office, and IT | `D01` (P3-D01), `D06` (P3-D06), `population_baseline.csv` |
| Independent assurance | Internal Audit (third line) | Must remain independent under board/audit oversight; must not run the security office or perform self-review | `D01` (P3-D01), `D05` (P3-D05), `D09` (P3-D09)[cite: 19, 21, 22, 23, 24, 25, 26, 27, 28, 29]

---

## 2. Workload by Type, Skills Mapping, and Productive Capacity

Per `D08`, workload evaluation must examine handling hours and full 12-month coverage rather than relying on ticket counts alone, and one full-time position supplies **1,350** productive case hours per year after leave, meetings, and training[cite: 22]. In the service desk workload export (`EVR-P3-0003`), recorded activity totals **84** tickets and **252.00** handling hours across four ticket types, alongside **57** weekly helpdesk tickets across the four populations (`population_baseline.csv`: **28** Warehouse, **14** Drivers, **9** Office, **6** IT) and **24** quarterly reporting events (`6` Warehouse, `4` Drivers, `6` Office, `8` IT)[cite: 19].

The table below reconciles ticket types and observed handling hours against available skills, productive capacity, and in-house vs. external responsibilities:

| Ticket / Work Type | Observed Tickets & Handling Hours | Skills Required & Productive Capacity Fit | In-House Accountability vs. External Provision | Evidence Reference |
| :--- | :--- | :--- | :--- | :--- |
| `vendor` (supplier / third-party) | **24** tickets; **90.00** handling hours | Requires supplier access/risk review (`IAM-AN`) and governance/register traceability (`GRC-AN`) within **1,350** productive hrs/FTE/yr | Supplier privilege sponsorship, risk review, and enterprise risk acceptance stay in-house | `EVR-P3-0003`, `D01`, `D03`, `D04`, `staffing_costs.csv` |
| `training` (awareness / enablement) | **24** tickets; **72.00** handling hours; 98% dashboard completion | Requires behavioural/reporting workflow alignment and governance tracking (`GRC-AN` / culture ownership) rather than passive HR completion counts | Behavioural metrics, reporting workflows, and culture interventions stay in-house | `EVR-P3-0003`, `D01`, `D06`, `population_baseline.csv` |
| `incident` (security / operational incidents) | **24** tickets; **54.00** handling hours; duty manager rotation | Requires incident playbooks, tabletops, and after-action coordination (`IR-AN`) against **1,350** productive hrs/FTE/yr; up to **120** duty hours in `VR-2027-11` | Playbooks, escalation ownership, and risk decisions stay in-house; external triage/duty support covers scoped hours | `EVR-P3-0003`, `D01`, `D03`, `D04`, `D08` |
| `access` (identity / entitlement / queue) | **12** tickets; **36.00** handling hours; **57** tickets/wk baseline (`28` WH, `14` DR, `9` OF, `6` IT) | Requires joiner/mover/leaver and quarterly privileged access reviews (`IAM-AN`) plus queue/RACI ownership (`GRC-AN`) within **1,350** productive hrs/FTE/yr | Privileged access reviews, named identity governance, and queue ownership stay in-house; initial triage can use vendor scope | `EVR-P3-0003`, `D01`, `D06`, `D07`, `D08`, `population_baseline.csv`[cite: 19, 21, 22, 23, 24, 26, 27, 29]

**Limits of equating historical handling hours with future demand:** Historical ticket counts and recorded handling hours reflect past process friction, shared scanner usage across shifts (`D06`, `EVR-P3-0007`), and current staffing constraints rather than true future demand[cite: 19, 24]. While `EVR-P3-0003` provides a specific ticket-type handling-hours breakdown (`84` tickets / `252.00` hours), `D08` notes that full 12-month hours-inclusive exports are needed to verify annual run-rate demand and that **1,350** productive hours/FTE/year is an authored planning assumption[cite: 22]. New controls (such as named shift scanner accounts `whop-01-s1`–`whop-06-s3` and quarterly privileged access reviews) or operational changes can shift future demand above or below historical figures[cite: 19, 22, 23, 24].

---

## 3. First Three Hires and Sequencing

Using `data/staffing_costs.csv` (one position maximum per `role_id`), the first three internal hires are[cite: 19]:

* **GRC Analyst (`GRC-AN`) — €79,000/year:** Owns risk and evidence registers, RACI stewardship, and decision-rights/policy traceability (`D01`, `raci_activities.csv`), addressing inconsistent governance ownership and evidence traceability
* **Identity & Supplier Access Analyst (`IAM-AN`) — €77,000/year:** Owns joiner/mover/leaver access governance, vendor access reviews, and quarterly privileged access reviews (`D01`, `D06`, `D07`), addressing ad-hoc access handling, IT ticket backlogs, and identity/supplier review gaps
* **Incident Response Coordinator (`IR-AN`) — €88,000/year:** Owns incident playbooks, tabletop coordination, and after-action reviews (`D01`, `D04`), addressing weekend/rotation gaps and anchoring incident coordination internally[cite: 19, 23, 26, 29]

If all three cannot be hired simultaneously, the sequencing is **GRC-AN (€79,000)** first to establish decision-rights and evidence discipline, **IAM-AN (€77,000)** second to address privileged/supplier access and identity governance, and **IR-AN (€88,000)** third alongside external triage/response support so playbooks and escalation ownership are anchored in-house[cite: 19, 26, 27, 29].

---

## 4. Outsourcing Comparison and Incident Response Gap

Procurement provides two quotes (`D03` and `D04`), and neither provides an independent audit opinion or replaces internal risk accountability[cite: 21, 26, 27].

* **Northbridge Security Services (`NB-2027-04`, `D03`) — €78,000/year:** Covers business-hours queue monitoring, initial event categorisation, and monthly ticket metrics[cite: 27]. It **excludes incident response and after-hours escalation to the customer's executive team**, with overages at **€180/hour** by separate order; its lower headline fee must not be treated as full incident lifecycle coverage[cite: 27].
* **Vellum Response Partners (`VR-2027-11`, `D04`) — €126,000/year:** Covers 24/7 triage, customer-data incident duty response, up to **120** response hours, and escalation playbook support, with additional response at **€160/hour**[cite: 26]. It **excludes ownership of enterprise risk acceptance and independent audit opinion**[cite: 26].

Covering the incident response gap excluded by Northbridge requires either contracting Vellum's response desk (`VR-2027-11`), funding an in-house `IR-AN` (€88,000) plus duty coverage, or paying overage hours—while retaining enterprise risk acceptance and governance decisions internally[cite: 19, 26, 27].

---

## 5. Budget Check and Assumptions

Under `D02`, the annual incremental budget envelope is **€365,000** for loaded employment and recurring external support combined (existing Head of IS salary funded separately)[cite: 28]. Combining the three hires (**GRC-AN €79,000 + IAM-AN €77,000 + IR-AN €88,000 = €244,000**) with **Northbridge (`NB-2027-04`, €78,000)** totals **€322,000**, staying **€43,000** below the **€365,000** ceiling (headroom for overages/contingency without hidden capitalisation)[cite: 19, 27, 28]. Combining the three hires (**€244,000**) with **Vellum (`VR-2027-11`, €126,000)** totals **€370,000**, which exceeds **€365,000** by **€5,000** (`D02` prohibits hidden capitalisation and requires explicit handling of anything above the envelope)[cite: 19, 26, 28].

Here are the confirmed figures and planning assumptions used in the budget check:
* **Confirmed pack and lab figures**
  * Annual incremental budget envelope: **€365,000**
  * Role annual loaded costs in `staffing_costs.csv`: `SEC-MGR` **€104,000**, `GRC-AN` **€79,000**, `IR-AN` **€88,000**, `IAM-AN` **€77,000**, `CUL-AN` **€72,000**, `SEC-OPS` **€81,000**
  * Vendor quotes: Northbridge (`NB-2027-04`) **€78,000/year** (**€180/hour** overage) and Vellum (`VR-2027-11`) **€126,000/year** (up to **120** response hours included, **€160/hour** additional response)
  * Baseline population figures in `population_baseline.csv`: **1,055** total headcount (**480** Warehouse, **320** Drivers, **190** Office, **65** IT), **57** weekly helpdesk tickets (**28** Warehouse, **14** Drivers, **9** Office, **6** IT), and **24** last-quarter reporting events
  * Ticket-type handling hours in `EVR-P3-0003`: **84** tickets and **252.00** handling hours (`vendor`: 24 tickets / 90.00 hrs; `training`: 24 tickets / 72.00 hrs; `incident`: 24 tickets / 54.00 hrs; `access`: 12 tickets / 36.00 hrs)
  * Authored planning assumption in `D08`: **1,350** productive case hours per full-time position per year after leave, meetings, and training
* **Planning assumptions and estimates**
  * Mapping role capabilities to functional gaps and estimating potential overage hours beyond contracted coverage
  * Using `D08`'s **1,350** productive case hours/year per FTE as an authored exercise planning assumption and verifying full 12-month run-rate hours alongside `EVR-P3-0003`[cite: 19, 22, 26, 27, 28]

---

## 6. Rejected Alternative

The most credible alternative—hiring **all five non-`SEC-MGR` roles** (`GRC-AN` €79,000 + `IR-AN` €88,000 + `IAM-AN` €77,000 + `CUL-AN` €72,000 + `SEC-OPS` €81,000 = **€397,000**) with no external vendor—exceeds the **€365,000** envelope by **€32,000**[cite: 19, 28]. Under that rejected option (or an option that omits dedicated internal `IAM-AN` or `GRC-AN` ownership), Corvant either breaches the CFO's €365,000 ceiling or lacks dedicated internal ownership for governance/RACI stewardship, identity/supplier privilege reviews, or after-hours/triage support within budget[cite: 19, 26, 27, 28].

---

## 7. Revisiting Task 0

In Task 0, an initial instinct when designing a security office is to hire across every visible function (`SEC-OPS`, `CUL-AN`, `IAM-AN`, `GRC-AN`, `IR-AN`) to cover all areas directly[cite: 19]. The pack evidence (`D02`, `D08`, `staffing_costs.csv`) contradicted that instinct: **€365,000** cannot fund all five roles (**€397,000**), and `D08` warns that counting tickets alone gives a misleading capacity requirement without full 12-month hours, clear first-line/HR/audit boundaries, and explicit vendor scope[cite: 19, 22, 28]. That changed the plan to three core hires (`GRC-AN`, `IAM-AN`, `IR-AN`) paired with scoped external support inside the **€365,000** limit[cite: 19, 27, 28].
