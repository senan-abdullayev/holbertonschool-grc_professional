# 3x02 — Statement of Applicability (Harborline P3: Ninety-Three Decisions)

ISMS-manager workpapers for Harborline Managed Services (harborline.local), preparing a 93-control ISO/IEC 27001:2022 Statement of Applicability for the booked certification stage 1 audit. All companies, people, accounts and records are fictional training data.

## Submission map

| File | Task | Purpose | Evidence source behind it |
|---|---|---|---|
| `README.md` | — | This map: every submitted file and its evidence source. | All sources listed below. |
| `instinct.md` | 0 | Ten provisional exclusions recorded **before** any evidence was read, each with a falsifiable question and the contrary source that could overturn it. | No evidence by design. It names the sources to test against: P1 `obligations.csv` and `scope.md`, P2 ISMS documentation map, D01–D03, and the portal cloud, service-desk and backup evidence. |
| `1a-flag.txt` | 1 | Checkpoint token issued by **Check my lab** after the cloud evidence covered all billed accounts. | Portal cloud export across all 18 billed accounts (incl. the billing-only account), cited by its EVR-P3 reference ID. |
| `soa.csv` | 3, revised in 5 | The single versioned 93-row SoA (5.1–5.37, 6.1–6.8, 7.1–7.14, 8.1–8.34). Header: `controlId,applicable,reasonType,reason,sourceId,implementationStatus,evidenceId,owner,decisionDate,reviewDate`. | D01 risk treatment plan, P1 `obligations.csv` / `scope.md`, P2 ISMS map, D02 current practice; implemented rows cite dated EVR-P3 portal receipts (service desk, directory, cloud, backup/restore). |
| `5a-flag.txt` | 5 | Checkpoint token issued by **Check my lab** after the grounded SoA was validated. | `soa.csv` as checked by the portal, plus at least one real EVR-P3 receipt. |
| `answer-auditor.md` | 4/5 | Response to the auditor's two disputed decisions (incl. the consultant's 5.23 exclusion). | D03 consultant draft SoA, `consultant_draft_soa.csv`, P1 obligations, and the full-population cloud EVR-P3 export. |
| `transfer.md` | 6 | Mapping of the legacy 2013-numbered client questionnaire to 2022 Annex A, keeping the historical citation. | D04 client questionnaire (2013 numbering), D05 ISO/IEC 27002:2022 attribute view, `soa.csv`. |
| `audit.txt` | final | Audit trail of portal evidence requests: reference ID, template, run-by, timestamp, row count and population hash. | Portal scope receipts (EVR-P3-NNNN). |

## Source documents (artifact pack)

| ID | File | Used for |
|---|---|---|
| D01 | `documents/D01_risk_treatment_plan.md` | Risk-driven selection rationale. |
| D02 | `documents/D02_current_practice.md` | Claimed practice; design evidence only, not operating proof. |
| D03 | `documents/D03_consultant_draft_SoA.md` | Consultant exclusions to challenge. |
| D04 | `documents/D04_client_questionnaire_legacy.md` | 2013-numbered questionnaire for edition mapping. |
| D05 | `documents/D05_control_attributes_workshop.md` | 27002:2022 attribute reference view. |
| — | `data/soa_blank_template.csv`, `data/consultant_draft_soa.csv` | 93-row preliminary inputs, not the final schema. |
| P1 | `obligations.csv`, `scope.md` | Legal/contract obligations and certification scope; obligation-driven controls stay applicable. |
| P2 | ISMS documentation map | Controlled policies and procedures (design evidence). |

## Evidence rules followed

- Evidence is cited by reference ID (EVR-P3-NNNN) with its timestamp and population; records are not copied wholesale.
- The cloud population covers every billed account (18), not the default service-only view (17).
- A policy is design evidence; "implemented" requires dated operating evidence. A backup job without a restore test does not prove recoverability.
- All files are UTF-8 and end with a newline.
