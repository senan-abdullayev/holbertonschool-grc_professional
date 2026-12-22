# 3x04 Internal audit checklist (Harborline P5 "Six Weeks to Surveillance")

Internal audit of **Ledgerline Payments** (the auditee, a certified Harborline client), then a corrective-action plan for **Harborline** (the audited supplier). All people, cases and records are fictional.

## Provenance and separation
- **Ledgerline evidence** comes only from the portal (http://localhost:8082, state P5, read-only) and the project pack. Every Ledgerline item cites its reference ID (EVR-P5-NNNN, LED-NNN, LL-SMP-NNN, LL-EV-NNN) with timestamp and population.
- **Harborline material** (cap.csv, and the supplier role in report.md) comes only from my P3 `soa.csv` and P4 `catalogue.csv`. No Ledgerline finding is used as Harborline evidence, and none the other way.
- **Independence:** Harborline operates part of Ledgerline's IT and employs the auditor. This self-review conflict, the safeguards and the provider-operated controls to hand to independent oversight are recorded in `audit-plan.md`. No change was requested on any auditee system.
- **Receipts:** none obtained yet. Each row below is filled in as the portal export is made.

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
- Sample frame: (pending: portal export, receipt ID and row count)
- Selection rule: (pending)

## Sources
- **Portal (P5):** read-only. Evidence requests and interviews only. Testimony is not operating proof.
- **Pack:** the `documents/` folder, design evidence only.
