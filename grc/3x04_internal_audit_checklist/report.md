# Internal audit report: Ledgerline Payments, pre-surveillance (H1-2026)

**Date:** 2026-12-22. **Accountable recipient:** Ledgerline top management (accountable executive), copy to the Operations Head. **Auditor:** Harborline-employed internal auditor (see Independence).

## Objective and scope
To test, before surveillance in six weeks, whether Ledgerline's stated ISO/IEC 27001:2022 controls operated in H1-2026. In scope: Ledgerline-operated processes in its records and service desk. Out of scope: Harborline-operated controls, and any change to systems (read-only).

## Criteria
ISO/IEC 27001:2022 clauses 9.1, 9.2 and 10.2 and the Annex A controls cited per finding, with D05's rules: a nonconformity needs a violated criterion; an observation shows none; an assertion is not support.

## Sample approach
I defined the frame: all sampled cases in both source systems, requested as an independent sample (EVR-P5-0001, 11 cases), plus the full ticket population (EVR-P5-0002, 55 tickets). The three tickets the Operations Head offered were not used. Interviews were leads only.

## Independence safeguards
Harborline operates part of Ledgerline's IT and employs me, a self-review threat. Safeguards: Harborline-operated controls are not graded and go to a separate qualified reviewer; no remediation or system change; independence declared in the file.

## Evidence trail (sha256)
- EVR-P5-0001 cases: 951940b5f260982295b1ee921b9337e6ef915ee35b5e1840bc5f102438d02990
- EVR-P5-0002 tickets: e5b0b5a5b0988d0fbc0acd0b352ad45c08c4ee96a7ec910a917235f8690b905b
- EVR-P5-0003 interview, Operations Head: dfab084101aedb9fd500a692b9276d29548271bac984c1e83a15efc484c99c09
- EVR-P5-0004 interview, Security Officer: c9de52f4fd0b5566d0d67d1ac8b062ce3981d1eccb274fe81f53aeeed0528df8

## Findings and grading
Major means repeated failure or one that defeats the control's purpose; Minor means one instance in the sample. Detail is in statements.md.

| ID | Case | Criterion | Condition | Grade |
|---|---|---|---|---|
| F-01 | LED-001 | A.5.18 | No quarterly access-review evidence for two cycles | Major |
| F-02 | LED-002 | A.8.5 | Enabled administrator bypasses enforced authentication | Major |
| F-03 | LED-003 | A.5.15 | Access activated before approval | Minor |
| F-04 | LED-004 | A.8.13 | Timed restore missed the agreed recovery target | Major |
| F-05 | LED-005 | A.8.8 | One server exceeds the target window | Minor |
| F-06 | LED-006 | A.5.19 | Vendor reassessment missed its cycle | Minor |
| F-07 | LED-007 | 9.2 | Notification outside the response target | Minor |
| F-08 | LED-008 | 9.1 | Measured outcome lacks date and owner | Minor |
| F-09 | LED-009 | 10.2 | Action closed without later verification | Minor |

Observations, no nonconformity: LED-010 (9.3) and LED-011 (A.8.13).

## Limits
This is a sample: results do not extend to the population. Causes are not established. LED-006 to 008 are dated after H1-2026 in the export, which Ledgerline is asked to confirm. Testimony was not accepted as proof.

## Recommendations
Correct each instance; find the root cause; set a corrective action with an owner; keep dated records for each control; test effectiveness afterwards. Retraining alone is not enough.

## Follow-up clock (proposed)
Owner responses by 2027-01-08; corrective-action plans by 2027-01-15; effectiveness check on a new independent sample from 2027-01-22, before surveillance.

This report does not state or imply a certification outcome, which rests with the certification body.
