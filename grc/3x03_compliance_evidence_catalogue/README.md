# 3x03: Compliance evidence catalogue (Harborline P4 "Prove It")

These are evidence-review workpapers for Harborline Managed Services, eight weeks before Stage 2. They test the claim that joiner/mover/leaver, backup and patch controls operate. All data is fictional.

## Submission map

| File | Task | Purpose | Evidence source |
|---|---|---|---|
| `README.md` | — | This map, plus the Task 4 sample frame and selection rule. | All sources below. |
| `instinct.md` | 0 | Five dated failure hypotheses, each with the independent evidence that would falsify it. | None by design (written before reading the evidence). |
| `1a-flag.txt` | 1 | Token for the complete leaver population (28 = 25 employees + 3 contractors). | EVR-P4 HR leaver export (pending). |
| `catalogue.csv` | — | 15 control-to-evidence records: test method, period, population, owner. | EVR-P4 exports; P3 `soa.csv` control set. |
| `sample.csv` | 4 | 25-ticket reproducible JML sample with exceptions by ID. | EVR-P4 JML ticket export (pending). |
| `4a-flag.txt` | 4 | Token for a reproducible sample with the correct exception set. | `sample.csv`. |
| `findings.md` | — | Findings (criterion, condition, cause, effect). | EVR-P4 exports. |
| `memo-owner.md` | — | Response to the service desk manager. | `findings.md`. |
| `6a-flag.txt` | 6 | Token for the approved RMM disable with nonconformity, verified after the change. | Change receipt plus post-change RMM export (pending). |
| `transfer.md` | — | Method transfer to another sector. | None (desk exercise). |
| `audit.txt` | — | Evidence trail: receipts, timestamps, populations, hashes. | EVR-P4 receipts. |

## Task 4 sample

- Sample frame: (pending: JML ticket export, receipt ID and row count)
- Selection rule: (pending)

## Sources

- **Artifact pack:** `documents/D01_joiner_mover_leaver_policy.md`, `D02_backup_control.md`, `D03_patch_scans_evidence.md` and `D04_CIS_safeguard_mapping.md`. These are design evidence only.
- **Portal (P4):** EVR-P4-NNNN exports, with ticket IDs (JML-NNN), account IDs (HA-RMM-NNN) and attachment IDs (ATT-NNN).
- **Continuity:** the P3 `soa.csv` control set.
