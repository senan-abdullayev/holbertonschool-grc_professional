# Transfer: hospital access controls

Desk exercise. The hospital and all six evidence items are **hypothetical**; no hospital system was accessed and no export was obtained.

## Scope
Question: did access to the electronic patient record (EPR) operate as required from 1 July to 30 September 2026, for joiners, leavers and privileged users, including agency staff and locums?
Out of scope: medical devices, physical access, other applications.

## Assumptions
HR and the staffing agency hold the roster; the EPR keeps its own accounts besides the directory; emergency ("break-glass") access exists and is allowed if reviewed.

## Criteria
ISO/IEC 27001:2022 Annex A 5.15 (access control), 5.16 (identity), 5.18 (access rights), 8.2 (privileged access), 8.5 (authentication), 8.15 (logging); clauses 9.1 (monitoring) and 10.2 (nonconformity). CIS v8.1 6.1, 6.2 (granting, revoking), 6.5 (MFA for admins), 8.2 (audit logs).

## Six evidence items
Grades: **strong** supports a conclusion on its question; **limited** supports only part; **weak** cannot support operation.

| Item | Timeframe | Completeness | Independence | Grade | Remaining uncertainty |
|---|---|---|---|---|---|
| E1. Access policy, approved March 2026 | point in time | design only | written by the control owner | weak | whether anyone follows it |
| E2. HR leaver list, Q3 | full period | employees only; agency and locums absent | independent of IT | limited | true leaver population |
| E3. Directory disable dates, exported 5 October | full period if disabled accounts retained | directory only | system record, run by IT | limited | EPR-local accounts |
| E4. EPR account export with status and last login, 5 October | state on one day, partial history | all EPR accounts if unfiltered | system record; extraction not observed | strong for current state | past re-enabling; shared accounts |
| E5. Screenshot of admin MFA setting, undated | unknown | one screen | supplied by the administrator | weak | date, scope, exemptions |
| E6. Break-glass review log, signed monthly | July and August; September missing | entries listed, not reconciled to EPR logs | reviewer also holds break-glass rights | limited | unlisted or self-reviewed use |

## Decision
**Not demonstrated.** I cannot conclude that EPR access control operated in Q3.
- Leaver removal: the population is incomplete (E2), so no full test is possible.
- Privileged MFA: no dated evidence (E5).
- Emergency access: review is incomplete and not independent (E6).
This is not a finding that the controls failed.

## New evidence that would change it
| Evidence | Effect |
|---|---|
| Agency and locum leaver rosters, joined with HR to E3 and E4 | all disabled within the policy time: leaver control effective for Q3; any late or enabled account: exception |
| Dated MFA registration and enforcement export for all admins, plus sign-in logs | full enforcement in Q3: MFA effective; any unapproved bypass: exception |
| EPR break-glass events for Q3, reconciled to reviews by an independent reviewer | all reviewed: effective; unreviewed events: exception |
| EPR account change history | a leaver re-enabled after removal would overturn an "effective" result |

## Next steps and limits
Ask HR, the agency and the EPR owner for the items above, and watch the extraction. One quarter says nothing about other periods. Patient safety matters: do not disable any account without clinical-owner approval and a fallback for urgent care.
