# Security Office Staffing, Workload, and Outsourcing Plan (`corvant.local`)

## 1. Baseline Capacity and Unassigned Work
Corvant Logistics has a baseline headcount of **1,055** across **Warehouse** (480), **Drivers** (320), **Office** (190), and **IT** (65), with **57** weekly helpdesk tickets and **24** reporting events in the last quarter[cite: 19]. CFO Clara Lindgren set an annual incremental Security Office budget envelope of **€365,000** for loaded employment and recurring external support combined (with the existing Head of Information Security salary funded separately), and one full-time role provides **1,350** productive case hours per year after leave, meetings, and training[cite: 22, 28].

The table below separates internal capacity already available from work currently unassigned or constrained across the organisation:

| Function / Area | Current Capacity & Internal Effort | Unassigned / Constraint Gap | Evidence Reference |
| :--- | :--- | :--- | :--- |
| Security leadership | Head of IS (`Nadia Hartmann`) with partial planning time; salary funded separately | Needs formal escalation and monitoring authority rather than informal coordination alone | `D01` (P3-D01), `D02` (P3-D02), `D05` (P3-D05), `D09` (P3-D09) |
| Governance, risk & RACI | Partial planning/ad-hoc oversight; P2 decision rights already enforced in VM | No dedicated risk/evidence register or RACI stewardship owner; must not act as own third-line auditor | `D01` (P3-D01), `D09` (P3-D09), `raci_activities.csv` |
| Access & identity governance | IT service desk handles ad-hoc requests; warehouse scanner migration moved shared accounts to named shift accounts | No dedicated risk review owner for privileged access or supplier entitlements; IT reports ticket backlogs | `D01` (P3-D01), `D06` (P3-D06), `D07` (P3-D07), `EVR-P3-0006`–`0009` |
| Incident response & escalation | Duty manager rotation; external quotes cover business-hours monitoring or 24/7 triage/duty response | Weekend coverage partially dependent on external support; no dedicated in-house Incident Response Coordinator yet; vendors exclude enterprise risk acceptance | `D01` (P3-D01), `D03` (P3-D03), `D04` (P3-D04), `D08` (P3-D08) |
| Security culture & measurement | HR learning admin tracks course completion (98% on training dashboard) | Tracks completion rather than changed behaviour across Warehouse, Drivers, Office, and IT | `D01` (P3-D01), `D06` (P3-D06), `population_baseline.csv` |
| Independent assurance | Internal Audit (third line) | Must remain independent under board/audit oversight; must not run the security office or perform self-review | `D01` (P3-D01), `D05` (P3-D05), `D09` (P3-D09) |[cite: 19, 21, 22, 23, 24, 25, 26, 27, 28, 29]

---

## 2. Workload, Capacity Context, and Limits of Historical Hours
The supplied artifact pack (`population_baseline.csv`, `D06`, `D08`, `README.txt`) provides weekly helpdesk ticket counts and quarterly reporting metrics, while explicitly noting that operational 12-month ticket-hour records must be requested through the lab portal rather than inferred from ticket counts alone[cite: 19, 20, 22, 24]. Because no full 12-month hours-by-ticket-type export is contained in the static pack, this plan does not treat unverified or partial hour figures as a confirmed 12-month hours-by-type ledger[cite: 20, 22].

| Population / Work Category | Observed Pack Metrics & Scope | In-House Accountability vs. External Provision | Evidence Reference |
| :--- | :--- | :--- | :--- |
| Warehouse | **480** headcount; **28** helpdesk tickets/week; **6** reporting events last quarter (0.21 suspicion rate); shared scanner handoffs across shifts | Named identity governance, operational workflow acceptance, and shift behaviour measurement require internal ownership and IT/warehouse coordination | `population_baseline.csv`, `D06`, `D07`, `EVR-P3-0006`–`0009` |
| Drivers | **320** headcount; **14** helpdesk tickets/week; **4** reporting events last quarter (0.13 suspicion rate); SMS reporting can interrupt route dispatch | Workflow-matched reporting and incident escalation ownership stay in-house | `population_baseline.csv`, `D06` |
| Office | **190** headcount; **9** helpdesk tickets/week; **6** reporting events last quarter (0.31 suspicion rate); annual training reminder known but forwarding low | Role-relevant awareness and risk ownership stay in-house; passive completion tracking by HR is not sufficient | `population_baseline.csv`, `D06` |
| IT | **65** headcount; **6** helpdesk tickets/week; **8** reporting events last quarter (0.48 suspicion rate); privileged-access review needed alongside ticket backlogs | Privileged access reviews, supplier privilege sponsorship/risk review, and enterprise risk acceptance stay in-house; initial triage can use external support within scope | `population_baseline.csv`, `D01`, `D06`, `D09` |[cite: 19, 21, 23, 24, 29]

**Reconciling workload with skills and productive capacity:** Under `D08`, one full-time role provides **1,350** productive case hours per year (**4,050** productive hours across three full-time roles), and workload exports must include both hours and a full 12-month period rather than counting tickets alone[cite: 22]. Matching demand to skills means `GRC-AN` covers governance, risk/evidence registers, and RACI stewardship; `IAM-AN` covers identity, joiner/mover/leaver, supplier access, and privileged reviews; and `IR-AN` covers playbooks, tabletops, after-action reviews, and incident coordination—while IT operations retains first-line system execution and Internal Audit provides independent third-line assurance[cite: 19, 21, 25, 29].

**Limits of equating historical handling hours with future demand:** Historical ticket counts and past handling hours reflect existing process bottlenecks, unmeasured or multi-shift shared accounts, and current staffing constraints rather than true future demand[cite: 19, 22, 24]. Adding controls (such as quarterly privileged access reviews or named scanner accounts) or changing processes can shift workload up or down independently of past ticket counts[cite: 19, 22, 23, 24].

---

## 3. First Three Hires and Sequencing
From `staffing_costs.csv` (one position maximum per `role_id`), the first three hires are[cite: 19]:

1. **GRC Analyst (`GRC-AN`) — €79,000/year:** Owns risk and evidence registers, RACI stewardship, and policy/decision-rights traceability (`D01`, `raci_activities.csv`). Addresses inconsistent governance ownership and evidence traceability.
2. **Identity & Supplier Access Analyst (`IAM-AN`) — €77,000/year:** Owns joiner/mover/leaver access governance, vendor access reviews, and quarterly privileged access reviews (`D01`, `D06`, `D07`). Addresses ad-hoc access governance, IT ticket backlogs, and identity/vendor review gaps.
3. **Incident Response Coordinator (`IR-AN`) — €88,000/year:** Owns incident playbooks, tabletop coordination, and after-action reviews (`D01`, `D04`). Addresses weekend/rotation coverage gaps and anchors incident coordination in-house.[cite: 19, 26, 29]

**Sequencing if all three cannot be hired simultaneously:** Hire **GRC-AN (€79,000)** first to establish decision-rights and evidence discipline, **IAM-AN (€77,000)** second to address privileged/supplier access and identity governance, and **IR-AN (€88,000)** third alongside external triage/response coverage so internal playbooks and escalation ownership are in place[cite: 19, 26, 27, 29].

---

## 4. Outsourcing Comparison and Incident Response Gap
Procurement provides two quotes (`D03` and `D04`), and neither provides an independent audit opinion or replaces internal accountability[cite: 21, 26, 27]:

* **Northbridge Security Services (`NB-2027-04`, `D03`) — €78,000/year:** Covers business-hours queue monitoring, initial event categorisation, and monthly ticket metrics[cite: 27]. **Excludes incident response and after-hours escalation to the customer's executive team**, with overages at **€180/hour** by separate order[cite: 27]. It cannot be treated as full incident lifecycle coverage despite its lower headline fee[cite: 27].
* **Vellum Response Partners (`VR-2027-11`, `D04`) — €126,000/year:** Covers 24/7 triage, customer-data incident duty response, up to **120** response hours, and escalation playbook support, with additional response at **€160/hour**[cite: 26]. It **excludes ownership of enterprise risk acceptance and independent audit opinion**[cite: 26].

To cover the incident response gap excluded by Northbridge, Corvant must either contract Vellum's response desk (`VR-2027-11`), fund an in-house `IR-AN` (€88,000) plus duty coverage, or pay overage hours—while retaining enterprise risk acceptance and governance accountability internally[cite: 19, 26, 27].

---

## 5. Budget Check and Assumptions
Under `D02`, the annual incremental budget envelope is **€365,000** for loaded employment and recurring external support combined (existing Head of IS salary funded separately)[cite: 28]. Combining the three hires (**GRC-AN €79,000 + IAM-AN €77,000 + IR-AN €88,000 = €244,000**) with **Northbridge (`NB-2027-04`, €78,000)** totals **€322,000**, leaving **€43,000** below the **€365,000** ceiling (headroom for overages/contingency without hidden capitalisation)[cite: 19, 27, 28]. Combining the three hires (**€244,000**) with **Vellum (`VR-2027-11`, €126,000)** totals **€370,000**, which exceeds **€365,000** by **€5,000** (`D02` prohibits hidden capitalisation and requires explicit handling of any budget overrun)[cite: 19, 26, 28].

* **Confirmed pack figures:** **€365,000** annual incremental budget envelope (`D02`); role annual loaded costs (`SEC-MGR` €104,000, `GRC-AN` €79,000, `IR-AN` €88,000, `IAM-AN` €77,000, `CUL-AN` €72,000, `SEC-OPS` €81,000 in `staffing_costs.csv`); vendor quotes of **€78,000** (`NB-2027-04`, €180/hr overage) and **€126,000** (`VR-2027-11`, up to 120 response hours included, €160/hr additional); **1,350** productive case hours/FTE/year (`D08`); and baseline headcount/ticket/reporting counts (`population_baseline.csv`)
* **Planning assumptions / estimates:** Treating **1,350** productive hours/FTE as the authored exercise benchmark (`D08`), mapping role capabilities to functional gaps, and estimating any overage hours beyond contracted coverage[cite: 19, 22, 26, 27, 28]

---

## 6. Rejected Alternative
The most credible alternative—hiring **all five remaining roles** (`GRC-AN` €79,000 + `IR-AN` €88,000 + `IAM-AN` €77,000 + `CUL-AN` €72,000 + `SEC-OPS` €81,000 = **€397,000**) with no external vendor—exceeds the **€365,000** envelope by **€32,000**[cite: 19, 28]. Under that rejected option (or an option that omits dedicated internal `IAM-AN`/`GRC-AN` ownership), Corvant either breaches the CFO's €365,000 ceiling or lacks dedicated internal ownership for governance/RACI stewardship, identity/supplier privilege reviews, or 24/7 response/triage support within budget[cite: 19, 26, 27, 28].

---

## 7. Revisiting Task 0
In Task 0, an initial instinct when designing a security office is to hire across every visible function (`SEC-OPS`, `CUL-AN`, `IAM-AN`, `GRC-AN`, `IR-AN`) to cover all areas directly[cite: 19]. The pack evidence (`D02`, `D08`, `staffing_costs.csv`) contradicted that instinct: **€365,000** cannot fund all five roles (**€397,000**), and `D08` warns against treating raw ticket counts as a standalone capacity measure without full 12-month hours, existing first-line/HR/audit boundaries, and explicit vendor scope[cite: 19, 22, 28]. That changed the plan to three core hires (`GRC-AN`, `IAM-AN`, `IR-AN`) paired with scoped external support inside the **€365,000** limit[cite: 19, 27, 28].
