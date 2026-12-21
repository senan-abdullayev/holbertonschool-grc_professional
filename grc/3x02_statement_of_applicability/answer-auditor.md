# Response to the Stage 1 auditor: two disputed SoA decisions

From: ISMS Manager, Harborline Managed Services. SoA: `soa.csv` v3, decided 2026-12-21.

We are not claiming a pass. For each decision we set out the evidence, what is still not implemented, and the follow-up.

## Decision 1: 5.23 (cloud services) is applicable, not excluded

- **Consultant draft:** excluded, "No cloud operations" (EVR-P3-0005).
- **Our decision:** applicable. Reason type: obligation + risk. Owner: Cloud Operations Lead.
- **Evidence:**
  - EVR-P3-0001 (2026-12-21T15:22:27Z, billing + service categories, 18 rows) shows 18 accounts billed to Harborline.
  - This includes the billing-only account CLD-07 (owner Finance). The default service-only view returns 17 rows and omits it.
  - D02 says IT treats cloud as out of scope, yet Harborline pays for a central cloud tenant.
  - OB-08 (NIS2 Art. 21 supply-chain security) applies.
- **Status:** not evidenced. All 18 accounts are marked `review-required`. EVR-P3-0002 holds no 5.23 operating record. The consultant's reference SD-5-23 does not exist in any export.
- **Not yet implemented:** a cloud-service policy, a supplier security review of the cloud provider, and the scope decision for each account.
- **Follow-up:**
  - 2027-01-29: scope decision on all 18 accounts (Cloud Operations Lead + Finance).
  - 2027-02-26: cloud provider assessment recorded in the service desk.
  - 2027-03-21: SoA re-review, with a new cloud export receipt.

## Decision 2: 8.13 (information backup) is applicable, and partial, not implemented

- **Consultant draft:** excluded, yet also marked implemented (EVR-P3-0005). The draft contradicts itself.
- **Our decision:** applicable. Reason type: obligation + risk. Owner: Service Delivery Manager.
- **Evidence:**
  - OB-11 (GDPR Art. 32: resilience and regular testing).
  - D01 (cloud backup dependencies, restore testing).
  - EVR-P3-0004 (2026-12-21T15:22:42Z, 12 restore tests) shows 10 pass and 2 fail: TEST-002 (Harborline Internal, 2026-08-02) and TEST-007 (Cedarfield Logistics, 2026-08-07).
- **Status:** partial. A successful backup job does not prove recovery, and two restores failed with no retest on record.
- **Not yet implemented:** root cause and retest for TEST-002 and TEST-007, and restore tests for the cloud accounts named `harborline-backup-*` (CLD-02, CLD-07, CLD-12, CLD-17; identified by name only, so their role needs confirming).
- **Follow-up:**
  - 2027-01-15: retest TEST-002 and TEST-007 and record the results.
  - 2027-02-15: first restore test for the cloud backup accounts.
  - 2027-03-21: SoA re-review. 8.13 moves to implemented only on a new passing EVR-P3 backup receipt.

## Limitations we disclose

- 5.23 and 8.13 are not marked implemented. Policies and interview notes (D02) are design evidence only.
- Related gaps: 8.5 and 8.2 are partial (EVR-P3-0003: HA-ADM-012 is privileged without MFA, and HA-ADM-004 has no MFA). 5.15 and 5.18 are design-only.
- The evidence population is as of 2026-12-21. Records after that date are not covered.
- The authority for each decision is the accountable owner named in `soa.csv`, with its decision and review dates. A consultant's signature is not authority.
