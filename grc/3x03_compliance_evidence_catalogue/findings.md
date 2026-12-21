# P4 findings (2026-12-21)

## F1. Contractor leaver kept an enabled RMM account
- **Criterion:** D01: leavers are disabled in the directory, IdP and RMM accounts; exceptions need a tracked nonconformity and owner. Annex A 5.18; CIS 6.2.
- **Condition:** PERSON-016 (JML-016) left 2026-06-15. AD and IdP were disabled that day. HA-RMM-016 was still enabled when observed 2026-07-04 (19 days), with no nonconformity. The ticket was closed "completed" and ATT-JML-016 claimed "disabled". The walkthrough statement that the steps were followed is contradicted.
- **Source:** EVR-P4-0001, 0002, 0003, 0009 (before), 0006, 0007, 0008.
- **Cause (hypothesis, unverified):** closure relied on a screenshot and did not check RMM state.
- **Effect:** a departed contractor retained remote-management access. Use of the account was not examined.
- **Owner:** Service Delivery Head.
- **Recommendation:** require an RMM state export before a leaver ticket closes; reconcile HR leavers with RMM monthly; review HA-RMM-016 sign-in logs from 2026-06-15.
- **Action:** RFC-P4-0001, approved by the Service Delivery Head and APPLIED 2026-12-21T19:11:48Z; nonconformity logged.
  - **Postcheck:** EVR-P4-0010 shows HA-RMM-016 disabled; only that row changed from EVR-P4-0009 (enabled accounts 55 to 54).
  - **Rollback:** re-enable HA-RMM-016 only if HR shows PERSON-016 re-engaged, under a new approved change. Not tested.
- **Status:** access removed. Cause not yet verified or corrected.

## F2. Two restore tests failed behind successful backup jobs
- **Criterion:** D02: a successful job does not prove restore; a failed restore means the control is not effective. Annex A 8.13; CIS 11.5.
- **Condition:** RESTORE-004 (Cedarfield, 2026-05-12) and RESTORE-009 (Northstar, 2026-04-12) failed; both jobs reported success. 11 of 13 restores succeeded. RESTORE-010 succeeded for Cedarfield on the same date as 004; the export does not show whether it is a retest.
- **Source:** EVR-P4-0005.
- **Cause (hypothesis, unverified):** job status is monitored but restore failures are not escalated.
- **Effect:** recovery of the affected client data is not assured.
- **Owner:** Service Delivery Head.
- **Recommendation:** log a nonconformity for each failure, retest with elapsed time and owner signoff, and record recovery objectives.
- **Status:** open. No change made.

## F3. Three leavers have no ticket
- **Criterion:** D01: ticket IDs and the leaver roster are compared. Annex A 5.18.
- **Condition:** HR lists 28 leavers; the ticket export has 25. PERSON-026, 027 and 028 have none. Their AD, IdP and RMM accounts are disabled.
- **Source:** EVR-P4-0001 to 0004, 0007.
- **Cause (hypothesis, unverified):** off-boarding done outside the ticket process, or an incomplete export.
- **Effect:** no approval or closure trail for three leavers; no residual access seen.
- **Owner:** Service Desk Manager.
- **Recommendation:** locate or raise the records and reconcile HR with tickets monthly.
- **Status:** open.

## Not concluded
Restore recovery objectives, patch scans and screenshot gaps (5 tickets) are limitations, recorded in catalogue.csv.
