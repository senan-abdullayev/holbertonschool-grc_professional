# 3x04 Internal audit checklist (Harborline P5 "Six Weeks to Surveillance")

Internal audit of **Ledgerline Payments** (the auditee, a certified Harborline client), then a corrective-action plan for **Harborline** (the audited supplier). All people, cases and records are fictional.

## Provenance and separation
- **Ledgerline evidence** comes only from the portal (http://localhost:8082, state P5, read-only) and the project pack. Every Ledgerline item cites its reference ID (EVR-P5-NNNN, LED-NNN, LL-SMP-NNN, LL-EV-NNN) with timestamp and population.
- **Harborline material** (cap.csv, and the supplier role in report.md) comes only from my P3 `soa.csv` and P4 `catalogue.csv`. No Ledgerline finding is used as Harborline evidence, and none the other way.
- **Independence:** Harborline operates part of Ledgerline's IT and employs the auditor. This self-review conflict, the safeguards and the provider-operated controls to hand to independent oversight are recorded in `audit-plan.md`. No change was requested on any auditee system.
- **Portal receipts:** none yet. No portal evidence has been requested; EVR-P5 receipts are added to `audit.txt` and the map below as each export is made.
- **Pack receipts** (files as supplied, sha256, not yet read when this README was written):

| Pack file | sha256 |
|---|---|
| `D01_Ledgerline_ISMS_file.md` | 1dab5846a1cc7504daa41854aa77fadad123875407e3e48a068b2d49a3c1bb5e |
| `D02_Ledgerline_prior_audit.md` | 05cf4e8b5ffbf00e06fc5f1f0c69e8120bd5e2df0f78605e3dc1991bf46c7539 |
| `D03_ledgerline_interview_notes.md` | 87046f7817aae1f87478408e5d10bfec1f07b1a99fdddf74af57c9b542c156ed |
| `D04_Harborline_Ledgerline_contract.md` | a7fa27a66bb6838488657492962a07fa2b666806068b8dad871787c43110e1c5 |
| `D05_Ledgerline_audit_criteria.md` | 2f3b5927940babf442782673936f1e8c4d4eaa7daacddb3524057d073d977d02 |

## Submission map

| File | Task | Purpose | Evidence source |
|---|---|---|---|
| `README.md` | all | This map and the Task 3 sampling frame and selection rule. | All sources below. |
| `instinct.md` | 0 | Five falsifiable hypotheses, written before any Ledgerline evidence. | None by design (project introduction only). |
| `audit-plan.md` | 1 | Scope, risk basis, independence conflict, safeguards. | Pack (ISMS file, previous report, contract). Receipts to be listed. |
| `checklist.csv` | 2 | Audit checklist, criterion to evidence. | Pack; ISO/IEC 27001:2022. |
| `3a-flag.txt` | 3 | Token for an independent sample across both source systems. | Portal receipt, to be listed. |
| `findings.csv` | 4 | Substantiated nonconformities only. | Portal case records and EVR-P5 receipts, to be listed. |
| `4a-flag.txt` | 4 | Token for the correct nonconformity set. | Portal check. |
| `statements.md` | 4 | Criterion, condition, evidence, impact for each finding. | As findings.csv. |
| `closing.md` | 6 | Closing-meeting response to management pushback. | statements.md. |
| `report.md` | 7 | Audit report. | All Ledgerline sources above. |
| `cap.csv` | 9 | Harborline corrective-action plan. | P3 `soa.csv`, P4 `catalogue.csv` (Harborline only). |
| `transfer.md` | 8 | Method applied to another sector. | None (desk exercise). |
| `audit.txt` | 9 | Evidence trail: receipts, timestamps, populations, hashes, unresolved questions. | All receipts. |

## Task 3 sampling
- Sample frame: not defined yet. It will be the portal case and ticket exports (receipt IDs and row counts recorded here) across both source systems.
- Selection rule: not defined yet. It will be written and reproducible before any case is selected.

## Sources
- **Portal (P5):** read-only. Evidence requests and interviews only. Testimony is not operating proof.
- **Pack:** the `documents/` folder, design evidence only.
