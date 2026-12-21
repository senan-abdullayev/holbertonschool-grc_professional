# 3x03: Compliance evidence catalogue (Harborline P4 "Prove It")

These are evidence-review workpapers for Harborline Managed Services, eight weeks before Stage 2. They test the claim that joiner/mover/leaver, backup and patch controls operate. All data is fictional.

## Submission map

| File | Task | Purpose | Evidence source |
|---|---|---|---|
| `README.md` | — | This map, plus the Task 4 sample frame and selection rule. | All sources below. |
| `instinct.md` | 0 | Five dated failure hypotheses, each with the independent evidence that would falsify it. | None by design (written before reading the evidence). |
| `1a-flag.txt` | 1 | Token for the complete leaver population (28 = 25 employees + 3 contractors). | EVR-P4-0001 (HR, employee + contractor, 28 rows), joined to EVR-P4-0002/0003/0004 (AD, IdP, RMM). |
| `catalogue.csv` | 3 | 15 control-to-evidence records (ISO 2022 + CIS v8.1 IDs, EXAMINE/INTERVIEW/TEST, population, result). | EVR-P4-0001..0008; pack D02/D03 (design only); P3 `soa.csv` control IDs. |
| `sample.csv` | 4 | 25-ticket reproducible JML sample with exceptions by ID. | EVR-P4-0007 (tickets), 0001 (employment type), 0002/0003/0004 (state), 0008 (screenshots). |
| `4a-flag.txt` | 4 | Token for a reproducible sample with the correct exception set. | `sample.csv`. |
| `findings.md` | — | Three findings (criterion, condition, cause, effect) and the RFC-P4-0001 action. | EVR-P4 exports. |
| `memo-owner.md` | — | Response to the service desk manager. | `findings.md`. |
| `6a-flag.txt` | 6 | Token for the approved RMM disable with nonconformity, verified after the change. | RFC-P4-0001; EVR-P4-0009 (before), EVR-P4-0010 (after). |
| `transfer.md` | — | Method transfer to another sector. | None (desk exercise). |
| `audit.txt` | — | Evidence trail: receipts, timestamps, populations, hashes. | EVR-P4-0001..0010, RFC-P4-0001. |

## Task 4 sample

- Sample frame: JML ticket export EVR-P4-0007, H1-2026, 25 tickets (JML-001..025).
- Selection rule: census, all 25 of 25. No random or judgemental selection was possible.
- Coverage: 22 employees, 3 contractors (JML-008, 016, 024). One exception: JML-016.
- Limits: the frame holds leavers only (no joiners or movers); leavers PERSON-026..028 have no ticket.

## Sources

- **Artifact pack:** `documents/D01_joiner_mover_leaver_policy.md`, `D02_backup_control.md`, `D03_patch_scans_evidence.md` and `D04_CIS_safeguard_mapping.md`. These are design evidence only.
- **Portal (P4):** EVR-P4-NNNN exports, with ticket IDs (JML-NNN), account IDs (HA-RMM-NNN) and attachment IDs (ATT-NNN).
- **Continuity:** the P3 `soa.csv` control set.
