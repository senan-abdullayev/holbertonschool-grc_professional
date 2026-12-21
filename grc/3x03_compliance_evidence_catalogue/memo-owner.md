# Leaver control: what the evidence supports

**To:** Service Desk Manager
**From:** GRC evidence review
**Date:** 2026-12-21
**Period tested:** leavers, first half of 2026

## Bottom line
Central account removal worked. The full leaver control did not: one contractor kept remote-management (RMM) access, and the ticket said the work was done. That account is now disabled. The process weakness that let it happen is not yet fixed.

## What worked
- AD and IdP accounts were disabled for **28 of 28** leavers, each on the leave date or the next day (EVR-P4-0001, 0002, 0003).
- RMM accounts were disabled for **27 of 28** (EVR-P4-0004).

## Exceptions
- **PERSON-016 (contractor, JML-016):** left 2026-06-15. HA-RMM-016 was still enabled on 2026-07-04, 19 days later, with no nonconformity. The ticket was closed "completed" and its screenshot (ATT-JML-016) claimed "disabled". The system state shows otherwise.
- **Tickets:** **25 of 28** leavers have one (EVR-P4-0007). PERSON-026, 027 and 028 have none. Their accounts were disabled, but there is no approval or closure trail.

## Limits of this test
- All 25 available tickets were tested. This is the whole ticket list, not a sample of a larger one, and it cannot speak for the three leavers without tickets, or for joiners and movers (none in the list).
- One review period only. It does not show how the control has operated since June.
- 5 tickets have no screenshot. Their account state was checked directly, and screenshots were not relied on.
- All 25 tickets show an opening date of 2026-06-15, later than some account removals, so they cannot show that requests came before action.
- We did not examine whether HA-RMM-016 was used after 2026-06-15.

## Done so far
Change RFC-P4-0001, approved by the Service Delivery Head, disabled HA-RMM-016 and logged the nonconformity. A new export (EVR-P4-0010) confirms it.

## Proposed repair (for your agreement)
Scope: leaver tickets only. No other accounts or systems.
1. A leaver ticket closes only with a dated AD, IdP and RMM state export for that person. A screenshot alone is not enough.
2. Every HR leaver, employee or contractor, gets a ticket. Reconcile HR, tickets and RMM monthly.
3. Review HA-RMM-016 sign-in logs from 2026-06-15, with the Security Team Lead.
4. Raise or locate records for PERSON-026, 027 and 028.

## How we will measure it

| Measure | Target | Check by |
|---|---|---|
| Sign-in review of HA-RMM-016 | completed and recorded | 2027-01-08 |
| Three missing records | 3 of 3 resolved | 2027-01-15 |
| Leavers since 2026-07-01 with a ticket | 100% | 2027-01-29 |
| Those leavers disabled in all three systems within 1 day | 100% | 2027-01-29 |
| Closed tickets with a state export (from 2027-01-01) | 100% | 2027-02-05 |

Any miss is logged as a nonconformity with an owner. Until the 2027-01-29 and 02-05 checks pass, we should not describe this control as effective.

Restore-test failures found in the same review are with the Service Delivery Head and are not covered here.
