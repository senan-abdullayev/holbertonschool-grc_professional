# Security Office Staffing, Workload, and Outsourcing Plan (`corvant.local`)

## 1. Baseline Capacity and Unassigned Work

Corvant Logistics has a total headcount of **1,055** across **Warehouse** (**480**), **Drivers** (**320**), **Office** (**190**), and **IT** (**65**), with **57** weekly helpdesk tickets and **24** reporting events in the last quarter[cite: 19]. Under `D02`, CFO Clara Lindgren set an annual incremental Security Office budget envelope of **€365,000** for loaded employment and recurring external support combined, with the existing Head of Information Security (`Head of IS`) salary funded separately, while `D08` states that one full-time position supplies **1,350** productive case hours per year after leave, meetings, and training[cite: 22, 28].

The table below separates internal capacity already available from work that is currently unassigned or constrained:

| Function / Area | Current Capacity & Internal Effort | Unassigned / Constraint Gap | Evidence Reference |
| :--- | :--- | :--- | :--- |
| Security leadership | Head of IS (`Nadia Hartmann`) with partial planning time; existing salary funded separately | Needs formal escalation and monitoring authority rather than informal coordination alone | `D01` (P3-D01), `D02` (P3-D02), `D05` (P3-D05), `D09` (P3-D09) |
| Governance, risk & RACI | Partial planning/ad-hoc oversight; P2 governance decision rights already enforced in VM | No dedicated risk/evidence register or RACI stewardship owner; must not act as its own third-line auditor | `D01` (P3-D01), `D09` (P3-D09), `raci_activities.csv` |
| Access & identity governance | IT service desk handles ad-hoc access requests; warehouse scanner remediation replaced shared accounts with named shift accounts (`whop-01-s1`–`whop-06-s3`) | No dedicated risk review owner for privileged access or supplier entitlements; IT reports ticket backlogs | `D01` (P3-D01), `D06` (P3-D06), `D07` (P3-D07), `EVR-P3-0006`–`0009` |
| Incident response & escalation | Duty manager rotation; vendor quotes provide business-hours queue monitoring or 24/7 triage and duty response | Weekend incident coverage relies partially on external support; no dedicated in-house Incident Response Coordinator yet; vendors exclude enterprise risk acceptance | `D01` (P3-D01), `D03` (P3-D03), `D04` (P3-D04), `D08` (P3-D08) |
| Security culture & measurement | HR learning admin tracks course completion (reported at 98% on training dashboard) | Measures course completion rather than changed behaviour across Warehouse, Drivers, Office, and IT | `D01` (P3-D01), `D06` (P3-D06), `population_baseline.csv` |
| Independent assurance | Internal Audit (third line) | Must remain independent under board/audit oversight; must not run the security office or perform self-review | `D01` (P3-D01), `D05` (P3-D05), `D09` (P3-D09)[cite: 19, 21, 22, 23, 24, 25, 26, 27, 28, 29]

---

## 2. Workload, Skills Mapping, and Limits of Historical Hours

The static artifact pack (`README.txt`, `data/population_baseline.csv`, `D06`, `D08`) provides weekly helpdesk ticket counts and last-quarter reporting metrics by population, and explicitly states that operational ticket-hour records are requested through the lab portal rather than bundled inside the pack[cite: 19, 20, 22, 24]. Because a full 12-month service desk handling-hours export broken down by ticket type is not provided in the static pack, this document does not invent or treat unverified 12-month hour totals by ticket type as confirmed data[cite: 20, 22].

| Population / Work Area | Observed Pack Metrics & Scope | In-House Accountability vs. External Provision | Evidence Reference |
| :--- | :--- | :--- | :--- |
| Warehouse | **480** headcount; **28** helpdesk tickets/week; **6** reporting events last quarter (0.21 reported suspicion rate); shared scanner handoffs across shifts | Named identity governance, operational workflow acceptance, and shift behaviour measurement require internal ownership and IT/warehouse coordination | `population_baseline.csv`, `D06`, `D07`, `EVR-P3-0006`–`0009` |
| Drivers | **320** headcount; **14** helpdesk tickets/week; **4** reporting events last quarter (0.13 reported suspicion rate); reporting suspicious SMS can interrupt route dispatch | Workflow-matched reporting and incident escalation ownership stay in-house | `population_baseline.csv`, `D06` |
| Office | **190** headcount; **9** helpdesk tickets/week; **6** reporting events last quarter (0.31 reported suspicion rate); annual training reminder known but forwarding is low | Role-relevant awareness and risk ownership stay in-house; passive completion tracking by HR is not sufficient | `population_baseline.csv`, `D06` |
| IT | **65** headcount; **6** helpdesk tickets/week; **8** reporting events last quarter (0.48 reported suspicion rate); privileged-access review needed alongside ticket backlogs | Privileged access reviews, supplier privilege sponsorship/risk review, and enterprise risk acceptance stay in-house; initial triage can use external support within scope | `population_baseline.csv`, `D01`, `D06`, `D09`[cite: 19, 21, 23, 24, 29]

**Linking workload, skills, and capacity:** `D08` establishes a planning assumption of **1,350** productive case hours per full-time position per year after leave, meetings, and training, and notes that workload exports must include both hours and the full 12-month period because counting tickets alone gives a misleading capacity requirement[cite: 22]. Aligning work with required capabilities in `staffing_costs.csv` and `D01` means internal specialists own governance/RACI stewardship (`GRC-AN`), joiner/mover/leaver, vendor access, and privileged access reviews (`IAM-AN`), and incident playbooks, tabletop coordination, and after-action reviews (`IR-AN`), while IT operations retains first-line system delivery and Internal Audit provides independent third-line assurance[cite: 19, 21, 25, 29].

**Limits of equating historical handling hours with future demand:** Historical ticket counts and past handling hours reflect existing process bottlenecks, unmeasured or multi-shift shared accounts, and current staffing constraints rather than true future demand[cite: 19, 22, 24]. Introducing new controls (such as named scanner accounts across shifts or quarterly privileged access reviews) or changing operational workflows can alter workload independently of historical ticket counts[cite: 19, 22, 23, 24].

---

## 3. First Three Hires and Sequencing

Using `data/staffing_costs.csv` (one position maximum per `role_id`), the first three internal hires are:

* **GRC Analyst (`GRC-AN`) — €79,000/year:** Owns risk and evidence registers, RACI stewardship, and decision-rights/policy traceability (`D01`, `raci_activities.csv`), addressing inconsistent governance ownership and evidence traceability
* **Identity & Supplier Access Analyst (`IAM-AN`) — €77,000/year:** Owns joiner/mover/leaver access governance, vendor access reviews, and quarterly privileged access reviews (`D01`, `D06`, `D07`), addressing ad-hoc access handling, IT ticket backlogs, and identity/supplier review gaps
* **Incident Response Coordinator (`IR-AN`) — €88,000/year:** Owns incident playbooks, tabletop coordination, and after-action reviews (`D01`, `D04`), addressing weekend/rotation gaps and anchoring incident coordination internally[cite: 19, 23, 26, 29]

If all three cannot be hired simultaneously, the sequencing is **GRC-AN (€79,000)** first to establish decision-rights and evidence discipline, **IAM-AN (€77,000)** second to address privileged/supplier access and identity governance, and **IR-AN (€88,000)** third alongside external triage/response support so playbooks and escalation ownership are anchored in-house[cite: 19, 26, 27, 29].

---

## 4. Outsourcing Comparison and Incident Response Gap

Procurement provides two quotes (`D03` and `D04`), and neither provides an independent audit opinion or replaces internal risk accountability[cite: 21, 26, 27]:

* **Northbridge Security Services (`NB-2027-04`, `D03`) — €78,000/year:** Covers business-hours queue monitoring, initial event categorisation, and monthly ticket metrics. It **excludes incident response and after-hours escalation to the customer's executive team**, with overages at **€180/hour** by separate order; its lower headline fee must not be treated as full incident lifecycle coverage[cite: 27].
* **Vellum Response Partners (`VR-2027-11`, `D04`) — €126,000/year:** Covers 24/7 triage, customer-data incident duty response, up to **120** response hours, and escalation playbook support, with additional response at **€160/hour**. It **excludes ownership of enterprise risk acceptance and independent audit opinion**[cite: 26].

Covering the incident response gap excluded by Northbridge requires either contracting Vellum's response desk (`VR-2027-11`), funding an in-house `IR-AN` (€88,000) plus duty coverage, or paying overage hours—while retaining enterprise risk acceptance and governance decisions internally[cite: 19, 26, 27].

---

## 5. Budget Check and Assumptions

Under `D02`, the annual incremental budget envelope is **€365,000** for loaded employment and recurring external support combined (existing Head of IS salary funded separately)[cite: 28]. Combining the three hires (**GRC-AN €79,000 + IAM-AN €77,000 + IR-AN €88,000 = €244,000**) with **Northbridge (`NB-2027-04`, €78,000)** totals **€322,000**, staying **€43,000** below the **€365,000** ceiling (headroom for overages/contingency without hidden capitalisation)[cite: 19, 27, 28]. Combining the three hires (**€244,000**) with **Vellum (`VR-2027-11`, €126,000)** totals **€370,000**, which exceeds **€365,000** by **€5,000** (`D02` prohibits hidden capitalisation and requires explicit handling of anything above the envelope)[cite: 19, 26, 28].

* **Confirmed pack figures**
  * Annual incremental budget envelope: **€365,000**
  * Role annual loaded costs in `staffing_costs.csv`: `SEC-MGR` **€104,000**, `GRC-AN` **€79,000**, `IR-AN` **€88,000**, `IAM-AN` **€77,000**, `CUL-AN` **€72,000**, `SEC-OPS` **€81,000**
  * Vendor quotes: Northbridge (`NB-2027-04`) **€78,000/year** (**€180/hour** overage) and Vellum (`VR-2027-11`) **€126,000/year** (up to **120** response hours included, **€160/hour** additional response)
  * Baseline population figures in `population_baseline.csv`: **1,055** total headcount (**480** Warehouse, **320** Drivers, **190** Office, **65** IT), **57** weekly helpdesk tickets (**28** Warehouse, **14** Drivers, **9** Office, **6** IT), and **24** last-quarter reporting events
  * Authored planning assumption in `D08`: **1,350** productive case hours per full-time position per year after leave, meetings, and training[cite: 19, 22, 26, 27, 28]
* **Planning assumptions and estimates**
  * Mapping role capabilities to functional gaps and estimating potential overage hours beyond contracted coverage
  * Using `D08`'s **1,350** productive case hours/year per FTE as an authored exercise planning assumption rather than a verified 12-month ticket-type hours ledger[cite: 19, 22, 26, 27, 28]

---

## 6. Rejected Alternative

The most credible alternative—hiring **all five non-`SEC-MGR` roles** (`GRC-AN` €79,000 + `IR-AN` €88,000 + `IAM-AN` €77,000 + `CUL-AN` €72,000 + `SEC-OPS` €81,000 = **€397,000**) with no external vendor—exceeds the **€365,000** envelope by **€32,000**[cite: 19, 28]. Under that rejected option (or an option that omits dedicated internal `IAM-AN` or `GRC-AN` ownership), Corvant either breaches the CFO's €365,000 ceiling or lacks dedicated internal ownership for governance/RACI stewardship, identity/supplier privilege reviews, or after-hours/triage support within budget[cite: 19, 26, 27, 28].

---

## 7. Revisiting Task 0

In Task 0, an initial instinct when designing a security office is to hire across every visible function (`SEC-OPS`, `CUL-AN`, `IAM-AN`, `GRC-AN`, `IR-AN`) to cover all areas directly[cite: 19]. The pack evidence (`D02`, `D08`, `staffing_costs.csv`) contradicted that instinct: **€365,000** cannot fund all five roles (**€397,000**), and `D08` warns that counting tickets alone gives a misleading capacity requirement without full 12-month hours, clear first-line/HR/audit boundaries, and explicit vendor scope[cite: 19, 22, 28]. That changed the plan to three core hires (`GRC-AN`, `IAM-AN`, `IR-AN`) paired with scoped external support inside the **€365,000** limit[cite: 19, 27, 28].
