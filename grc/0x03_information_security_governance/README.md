# Corvant Logistics (`corvant.local`) — Year-One Governance Review & 2028 Proposal

## Governance Baseline Inputs
This project builds on prior governance inputs rather than replacing them:
* **P1 `cut.md`:** Records the initiatives funded or deferred under the €760,000 year-one ceiling `[from cut.md]`.
* **P2 `rights.md`:** Establishes decision, approval, and escalation authorities `[from rights.md]`.
* **P3 `raci.csv`:** Defines security office and operational responsibilities across activities `R01`–`R15` `[from raci.csv]`.
* **P4 Artifact Pack & Lab (`EVR-P4-NNNN`):** Supplies the Year-One simulation run, last year's slide, the October 2027 Arkwell Automation breach report, and live portal evidence from Active Directory, the service desk, the monitoring module, the phishing module, and the backup console.

---

## Deliverable Inventory

| Deliverable | Purpose | Evidence & Governance Sources |
| :--- | :--- | :--- |
| `README.md` | Inventories each submitted deliverable in the directory and identifies the evidence and governance inputs behind it | Prior `cut.md`, `rights.md`, `raci.csv`, P4 pack, and `EVR-P4-NNNN` portal exports |
| `forecast.md` | Records pre-run expectations for three material P1 funding/deferral decisions, testable observations, evidence systems, confounders, a post-Arkwell third-party exposure prediction, and P2 reconsideration ownership before running Year One | P1 `cut.md`, P2 `rights.md`, P3 `raci.csv`, P4 pack (Arkwell breach report) |
| `events.txt` | Reconstructs the 2027 programme timeline and traces observed events to funded or deferred `cut.md` choices, separating association from proven causation and avoiding blanket attribution to Arkwell | Year-One run, P1 `cut.md`, P2 `rights.md`, P3 `raci.csv`, and `EVR-P4-NNNN` evidence |
| `2a-flag.txt` | Stores the `Completeness: Population of each metric` flag issued by `Check my lab` after verifying population-complete exports | Portal `EVR-P4-NNNN` exports (patch eligible/excluded, access reviews by system and date, 2027 restore tests) and `Check my lab` |
| `metrics.csv` | Specifies reproducible KPI/KRI definitions with source, population, numerator, denominator, period, calculation, unit, target/threshold, owner, and limitations | P2 `rights.md`, P3 `raci.csv`, and `EVR-P4-NNNN` evidence schemas |
| `values.csv` | Computes the six evidence-based metric values from exported 2027 rows reconciled to declared populations and lab validation tolerances | Year-One run and `EVR-P4-NNNN` raw exports from portal modules |
| `4-flag.txt` | Stores the `Values: Six metrics within tolerance in values.csv` flag issued by `Check my lab` after matching the backend oracle | `values.csv`, Year-One run, and `Check my lab` |
| `board-pack.md` | Presents the December 2027 board review findings, misleading green-dashboard patterns, trends, uncertainties, and requested decisions rather than a raw data dump | Year-One run, `metrics.csv`, `values.csv`, `events.txt`, P4 pack, and `EVR-P4-NNNN` |
| `year2.md` | Proposes a 2028 investment and risk-trade-off plan constrained to a €500,000 maximum using only pack/lab costs and verified outcomes | `board-pack.md`, `values.csv`, `events.txt`, P4 pack, and `EVR-P4-NNNN` |
| `board.md` | Provides defensible executive answers to board challenges without inflating claims, hiding trade-offs, or fabricating figures | `board-pack.md`, `year2.md`, `metrics.csv`, `values.csv`, `events.txt`, and `EVR-P4-NNNN` |
| `transfer.md` | Transfers the measurement and governance method to another programme and explains how individual metrics are defended | `metrics.csv`, `values.csv`, `board-pack.md`, P2 `rights.md`, and P3 `raci.csv` |
| `audit.txt` | Documents audit-trail provenance, population reconciliation, missing-vs.-zero handling, tolerance checks, and limitations | `metrics.csv`, `values.csv`, `events.txt`, `2a-flag.txt`, `4-flag.txt`, and `EVR-P4-NNNN` |
