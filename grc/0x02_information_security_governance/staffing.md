# Security Office Staffing, Workload, and Outsourcing Plan (`corvant.local`)

## 1. Baseline Capacity and Unassigned Work
Corvant Logistics has a total baseline headcount of **1,055** staff across Warehouse (**480**), Drivers (**320**), Office (**190**), and IT (**65**), averaging **57** helpdesk tickets per week and **24** reporting events in the last quarter. Under `D02`, CFO Clara Lindgren established an annual incremental Security Office budget envelope of **€365,000** for loaded employment and recurring external support combined, while the existing Head of Information Security (`Head of IS`) salary is funded separately and one full-time role supplies **1,350** productive case hours per year after leave, meetings, and training.

The table below separates internal capacity already available from work currently unassigned or constrained across the organisation:

| Function / Area | Current Capacity & Internal Effort | Unassigned / Constraint Gap | Evidence Reference |
| :--- | :--- | :--- | :--- |
| Security leadership | Head of IS (`Nadia Hartmann`) with partial planning time; existing salary funded separately | Needs formal escalation and monitoring authority rather than relying solely on informal coordination | `D01` (P3-D01), `D02` (P3-D02), `D05` (P3-D05), `D09` (P3-D09) |
| Governance, risk & RACI | Partial planning/ad-hoc oversight; P2 decision rights already enforced in VM | No dedicated risk/evidence register or RACI stewardship owner; must not act as its own third-line auditor | `D01` (P3-D01), `D09` (P3-D09), `raci_activities.csv` |
| Access & identity governance | IT service desk handles ad-hoc requests; warehouse scanner migration (`RFC-P3-0006`) moved 6 shared accounts to named shift accounts | No dedicated risk review owner for privileged access or supplier entitlements; IT reports ticket backlogs | `D01` (P3-D01), `D06` (P3-D06), `D07` (P3-D07), `EVR-P3-0006`–`0009` |
| Incident response & escalation | Duty manager rotation; vendor quotes provide business-hours queue monitoring or 24/7 triage/duty support | Weekend coverage partially dependent on external support; no dedicated in-house Incident Response Coordinator yet; vendors exclude enterprise risk acceptance | `D01` (P3-D01), `D03` (P3-D03), `D04` (P3-D04), `D08` (P3-D08) |
| Security culture & measurement | HR learning admin tracks course completion (reported at 98% on training dashboard) | Measures completion rather than changed behaviour across Warehouse, Drivers, Office, and IT | `D01` (P3-D01), `D06` (P3-D06), `population_baseline.csv`, `EVR-P3-0001`–`0002` |
| Independent assurance | Internal Audit (third line) | Must remain independent under board/audit oversight; must not run the security office or perform self-review | `D01` (P3-D01), `D05` (P3-D05), `D09` (P3-D09) |

---

## 2. Workload, 12-Month Hours Reconciliation, and Limits of Historical Hours
Per `README.txt` and `D08`, the static artifact pack (`data/population_baseline.csv`) provides weekly helpdesk ticket averages (**57** tickets/week total: **28** Warehouse, **14** Drivers, **9** Office, **6** IT) and last-quarter reporting events (**6** Warehouse [0.21], **4** Drivers [0.13], **6** Office [0.31], **8** IT [0.48]), whereas full 12-month ticket-hour records are requested from the lab portal rather than shipped inside the zip archive. Where a 12-month export has not been pulled into the pack, **12-month handling hours by ticket type cannot be claimed as confirmed historical actuals** without risking double-counting or conflating ticket volume with hours; instead, the table below records what is confirmed from the pack/portal (`EVR-P3-0003` showed **84** tickets and **252.00** handling hours across `vendor`, `training`, `incident`, and `access`) alongside explicit 52-week ticket projections and capacity checks against the **1,350** productive hours/FTE/year benchmark in `D08` (**4,050** productive hours/year across 3 FTEs).

| Ticket / Work Stream | Observed Frequency & Annual / Period Volume | In-House Accountability vs. External Provision | Evidence Reference |
| :--- | :--- | :--- | :--- |
| Helpdesk & triage / queue work | **57 tickets/week** baseline (**28** Warehouse, **14** Drivers, **9** Office, **6** IT; **2,964** projected tickets over 52 weeks if unadjusted); **84** tickets / **252.00** hrs in `EVR-P3-0003` | Queue ownership and security escalation accountability stay in-house; initial event categorisation/triage can be externally assisted within quote scope | `population_baseline.csv`, `D03`, `D04`, `D08`, `EVR-P3-0003` |
| Vendor & access governance | **24** vendor tickets (**90.00** hrs) and **12** access tickets (**36.00** hrs) in `EVR-P3-0003`; IT reports ticket backlogs | Privileged access reviews, supplier privilege sponsorship/risk review, and enterprise risk acceptance must remain in-house (`IAM-AN` / `GRC-AN`) | `D01`, `D06`, `D09`, `staffing_costs.csv`, `EVR-P3-0003` |
| Incident response & escalation | **24** incident tickets (**54.00** hrs) in `EVR-P3-0003`; duty manager rotation with weekend gap; up to **120** included duty hours in `VR-2027-11` | Incident playbooks, escalation ownership, and risk decisions stay in-house (`IR-AN`); after-hours/duty response hours can use external support up to contract limits | `D01`, `D03`, `D04`, `D08`, `EVR-P3-0003` |
| Security awareness & culture | **24** training tickets (**72.00** hrs) in `EVR-P3-0003`; **24** quarterly reporting events (`6+4+6+8`) and 98% dashboard completion | Behaviour metrics, reporting workflows, and culture interventions require in-house security ownership rather than passive HR completion tracking | `D06`, `population_baseline.csv`, `EVR-P3-0001`–`0003` |

**Reconciling workload with available skills and productive capacity:** Under `D08`, one FTE provides **1,350** productive case hours/year (**4,050** hours across three hires). Rather than treating raw ticket counts or a single partial export (`EVR-P3-0003`) as a fixed 12-month hours ledger, workload must be matched to specialist skills and realistic capacity: `GRC-AN` covers governance, risk/evidence registers, and RACI stewardship; `IAM-AN` covers identity, joiner/mover/leaver, supplier access, and privileged reviews; and `IR-AN` covers playbooks, tabletops, after-action reviews, and incident coordination—while IT operations retains first-line system execution and Internal Audit retains independent third-line assurance.

**Limits of equating historical handling hours with future demand:** Historical ticket counts and past handling hours reflect past process friction and existing staffing rather than true future demand. As `D08` notes, ticket counts alone give a misleading capacity picture without full 12-month hours, and `D06` shows warehouse scanner handoffs and driver dispatch friction distort attribution and reporting. New controls (such as named scanner accounts across three shifts and quarterly privileged reviews) can create new work, while better playbooks or tooling can reduce repetitive tickets.

---

## 3. First Three Hires and Sequencing
Using `staffing_costs.csv` (one position per `role_id` maximum), the first three internal hires are:

1. **GRC Analyst (`GRC-AN`) — €79,000/year:** Owns risk and evidence registers, RACI stewardship (`R01`–`R15`), and audit/policy traceability (`D01`, `raci_activities.csv`). Addresses governance and evidence gaps so the Head of IS is not bogged down in manual register upkeep.
2. **Identity & Supplier Access Analyst (`IAM-AN`) — €77,000/year:** Owns joiner/mover/leaver access governance, vendor access reviews, and quarterly privileged access reviews (`D01`, `D06`, `D07`). Directly addresses ad-hoc access handling, IT ticket backlogs, and warehouse/supplier identity governance.
3. **Incident Response Coordinator (`IR-AN`) — €88,000/year:** Owns incident playbooks, tabletop exercises, after-action reviews, and incident coordination (`D01`, `D04`). Reduces weekend/rotation gaps and prevents reliance on external vendors for internal incident coordination.

**Sequencing if all three cannot be hired at once:** Hire **GRC-AN (€79,000)** first to establish decision-rights traceability and governance controls, **IAM-AN (€77,000)** second to close high-risk access/vendor/identity exposure, and **IR-AN (€88,000)** third alongside external triage/response coverage so incident playbooks and escalation paths are anchored in-house.

---

## 4. Outsourcing Comparison and Incident Response Gap
Procurement has two quotes (`D03` and `D04`), and neither provides an independent audit opinion or replaces internal accountability:

* **Northbridge Security Services (`NB-2027-04`, `D03`) — €78,000/year:** Covers business-hours queue monitoring, initial event categorisation, and monthly ticket metrics. **Excludes incident response and after-hours escalation to the customer's executive team**, with overages at **€180/hour** by separate order. Although cheaper on headline price, it leaves incident response and after-hours executive escalation uncovered.
* **Vellum Response Partners (`VR-2027-11`, `D04`) — €126,000/year:** Covers 24/7 triage, customer-data incident duty response, up to **120** response hours, and escalation playbook support, with additional response at **€160/hour**. It still **excludes ownership of enterprise risk acceptance and independent audit opinion**.

Covering the incident response gap left by Northbridge requires either buying Vellum's response desk (`VR-2027-11`), funding an in-house `IR-AN` (€88,000) plus duty coverage, or paying overage hours—none of which transfers enterprise risk acceptance (`R03`/`R11`/governance decisions) outside the organisation.

---

## 5. Budget Check and Assumptions
Under `D02`, the annual incremental budget envelope is **€365,000** (with existing Head of IS salary funded separately). Pairing the three internal hires (**GRC-AN €79,000 + IAM-AN €77,000 + IR-AN €88,000 = €244,000**) with **Northbridge Security Services (`NB-2027-04`, €78,000)** totals **€322,000**, staying **€43,000** below the **€365,000** ceiling (leaving headroom for overages/contingency without hidden capitalisation). By contrast, pairing the three hires (**€244,000**) with **Vellum Response Partners (`VR-2027-11`, €126,000)** totals **€370,000**, which exceeds **€365,000** by **€5,000** (`D02` prohibits hidden capitalisation and requires explicit handling of anything above the envelope).

* **Confirmed pack/lab figures:** Budget envelope of **€365,000** (`D02`); role annual loaded costs (`SEC-MGR` €104,000, `GRC-AN` €79,000, `IR-AN` €88,000, `IAM-AN` €77,000, `CUL-AN` €72,000, `SEC-OPS` €81,000 in `staffing_costs.csv`); vendor quotes of **€78,000** (`NB-2027-04`, €180/hr overage) and **€126,000** (`VR-2027-11`, 120 hrs included, €160/hr additional); planning benchmark of **1,350** productive case hours/FTE/year (`D08`); baseline headcount/ticket/reporting figures (`population_baseline.csv`); and `EVR-P3-0003` (84 tickets, 252.00 hrs).
* **Planning assumptions / estimates:** 52-week ticket projections from weekly averages (`57 * 52 = 2,964` tickets), treating **1,350** productive hours/FTE as internal capacity (`D08` notes this is an authored exercise assumption), and estimating potential overage hours beyond included hours.

---

## 6. Rejected Alternative
The most credible alternative—hiring **all five remaining roles** (`GRC-AN` €79,000 + `IR-AN` €88,000 + `IAM-AN` €77,000 + `CUL-AN` €72,000 + `SEC-OPS` €81,000 = **€397,000**) with zero external vendor—exceeds the **€365,000** envelope by **€32,000**. Under that rejected option (or under a vendor-heavy option that omits internal `IAM-AN`/`GRC-AN` capacity), Corvant either breaches CFO budget discipline or lacks dedicated in-house specialist ownership for structured governance/RACI stewardship, identity/supplier privilege reviews, or after-hours/triage coverage without exceeding budget.

---

## 7. Revisiting Task 0
In Task 0, an initial instinct when sizing a security office is to add headcount across every visible function (`SEC-OPS`, `CUL-AN`, `IAM-AN`, `GRC-AN`, `IR-AN`) to cover all bases. The evidence in `D02`, `D08`, and `staffing_costs.csv` contradicted that instinct: **€365,000** cannot fund all five roles (**€397,000**), and `D08` shows raw ticket counts alone overstate capacity needs without looking at actual hours, existing first-line/HR/audit boundaries, and targeted vendor scope. That changed the approach to a focused three-hire core (`GRC-AN`, `IAM-AN`, `IR-AN`) paired with disciplined external support within the **€365,000** ceiling.
```[cite: 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29]

### Next Steps
1. Save the revised `staffing.md` under `grc/0x02_information_security_governance/staffing.md`, push it to your repository, and re-run the Task 3 auto-grader check[cite: 19, 20, 22, 27, 28].
   * *Verification:* Confirm `Actual workload hours and skills ground staffing` evaluates to `TRUE`[cite: 22, 28].

Would you like to check any other deliverable in `grc/0x02_information_security_governance/`?
