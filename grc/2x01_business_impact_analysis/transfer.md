# Transfer: Business Impact Analysis for a University Enrollment Platform

**Scenario:** A university's enrollment platform becomes unavailable during admission week.

**Status of this document:** Every number below is a working assumption chosen to show the method. None is measured. The university has not supplied records, and nothing here should be read as evidence. Each assumption is labelled with how it would be confirmed.

## 1. The organization and its business objectives

A public university admits students through an online enrollment platform. Applicants submit documents and fees, receive offers, accept places, register for courses and pay deposits. Admission week is the period when the most offers are issued and accepted.

Business objectives the platform supports:

1. **Fill the places.** Meet the target intake for each programme, because tuition income depends on it.
2. **Treat applicants fairly and lawfully.** Honour published deadlines, equal-treatment duties and data protection rules for personal and financial data.
3. **Protect reputation.** Applicants and families compare universities, and a failed admission week is visible.
4. **Meet partner and regulator obligations.** Examples are government funding returns, visa sponsorship deadlines and accreditation reporting.
5. **Keep staff able to work.** Admissions, registry and finance staff need the data to process cases.

## 2. Working assumptions

All of these are hypotheses to test, not facts.

| # | Assumption | How to confirm |
|---|---|---|
| A1 | The platform is the only channel for accepting offers and taking deposits. | Process map and interview with the registrar |
| A2 | Offers carry acceptance deadlines, and some are tied to external dates (visa, funding). | Admissions calendar and policy documents |
| A3 | Applicants can contact the admissions office by phone and email as a manual route, with limited capacity. | Interview, plus a record of past call volumes |
| A4 | Deposit payments go through a third-party payment provider that the platform calls. | Dependency map and supplier contract |
| A5 | The last backup of the enrollment database ran successfully, but nobody has restored it end to end. | Backup logs and a request for restore test records |
| A6 | Data entered during the outage window is lost if the system is restored from the last backup. | Backup schedule and database replication design |
| A7 | Impact grows over time. The first hours are mostly inconvenience, and later hours risk missed deadlines and lost applicants. | Interviews and applicant behaviour data |
| A8 | The admissions director owns the business tolerance, not IT. | Governance and delegation records |

## 3. Interview plan

Use neutral, open questions. Do not suggest figures. Ask each owner for the basis of their answer.

| Interviewee | Purpose | Example neutral questions |
|---|---|---|
| Registrar / admissions director | Business tolerance, deadlines, minimum service | What happens to an applicant who cannot accept an offer for a few hours, a day or three days? What is the smallest service you could run? |
| Finance (fees and deposits) | Revenue timing and payment dependencies | What happens to deposits and refunds if payments cannot be taken? What do you rely on to reconcile them? |
| IT service owner | Dependencies and recovery capability | What does the platform depend on? When was a full restore last tried, and how long did it take? |
| International office / compliance | Legal and external deadlines | Which dates are set by authorities or partners, and what happens if they are missed? |
| Student support / communications | Manual alternatives and reputational impact | How many enquiries come in during a normal admission week, and how do you handle them today? |
| Third-party provider contacts | Supplier commitments | What do you commit to, and what is excluded? |

For blanket claims such as "everything is critical immediately", ask what is different at 1 hour compared with 24 hours, what has happened before, and what evidence supports the claim. Record it as an assertion until it is tested.

## 4. Impact over time (hypothesised outline)

Shapes only. No figures are asserted until the university supplies data.

| Elapsed time | Likely qualitative impact | Quantity to measure |
|---|---|---|
| 0-4 hours | Applicants cannot log in or accept offers. Support lines get more calls. Low permanent harm if the outage ends. | Normal hourly submissions and acceptances during admission week |
| 4-24 hours | Some applicants miss internal deadlines. Staff start manual workarounds. Social media complaints begin. | Share of offers with a deadline in this window; call volume against capacity |
| 24-72 hours | Deadline extensions needed. Some applicants accept places elsewhere. Visa and funding dates come under pressure. | Offers that expire, acceptance rate before and after, external deadlines |
| Over 72 hours | Intake targets at risk. Regulatory and contractual breaches possible. Reputational harm lasts. | Tuition per lost enrollment, penalty clauses, regulator rules |

Quantitative impact would be calculated as: `lost enrollments × tuition per enrollment`, plus extra staff cost and any contractual penalties. The inputs are not known, so no result is given.

## 5. Proposed recovery objectives (assumptions, to be decided by the business owner)

| Item | Working assumption | Reasoning | Status |
|---|---|---|---|
| MTPD | 72 hours during admission week | Beyond about three days, offers expire and applicants commit elsewhere | Hypothesis; admissions director to decide |
| Business RTO | 8 hours, less than the MTPD | Enough to resume before the first deadline pressure builds | Hypothesis; owner to approve |
| RPO | 1 hour | Re-entering a few hours of acceptances is manageable, but a day is not | Hypothesis; depends on backup design |
| Minimum service | Offer acceptance and deposit capture only, with course registration deferred | Protects the revenue and deadline-critical steps first | Hypothesis; confirm with registrar |

The business RTO is a business need. It must not be copied from whatever IT can currently achieve, and IT's measured restore time must be compared with it, not substituted for it.

## 6. Challenging the untested backup

A report that backups succeeded shows that jobs ran. It does not show that the data can be restored or that the platform will work afterwards.

Questions to challenge it:
- Has a full restore of the enrollment database, including dependent services, ever been done end to end, and how long did it take?
- Does the restore include configuration, integrations with the payment provider and identity service, and the application itself?
- What is the backup frequency, and what is the real RPO it gives?
- Are backups kept separately from the production environment, and protected from the same failure or an attack?
- Who verified the restored data, and how?

**Must be measured:** the restore duration (start, end, elapsed) from a timed full restore, and the data loss (the difference between the last backup and the failure point).

**Merely hypothesised until then:** that the restore will work, that it will take under 8 hours, and that data loss will stay within 1 hour.

## 7. Defensible scenario and measurement choices

1. **Test in peak and off-peak scenarios separately.** Admission week has far higher volume and deadline pressure than a normal week. A single average would hide the peak risk. Measure hourly transaction volumes for both.
2. **Measure time-dependent loss, not one flat figure.** Use checkpoints such as 1, 4, 8, 24 and 72 hours. Impact is not constant, and the checkpoints show when the loss accelerates.
3. **Run a timed end-to-end restore in a test environment.** This is the only way to find the real recovery duration. Include the dependent services, and record it with identifiers and timestamps.
4. **Map dependencies from observed traffic, not only from the documented map.** Review connection and integration logs for the full admission week, all services, so hidden dependencies show up. A sample or a single day could miss them.
5. **Separate sources.** Keep owner claims, measured values, vendor commitments and assumptions in separate columns, so each can be challenged separately.

## 8. Facts to request before finalising a decision

1. **Results of the last timed full restore of the enrollment platform** (date, scope, start and end times, who validated it), together with backup frequency and retention. Without this, the RTO and RPO are untested and the backup stays unproven.
2. **The admissions calendar with hourly volumes and external deadlines for admission week.** This should cover offers issued, acceptances, deposits taken, and fixed visa, funding and regulator dates. Without it, the impact over time and the MTPD cannot be quantified.

## 9. What would change the proposal

- A measured restore longer than 8 hours would mean the business must either fund faster recovery or accept the risk formally.
- A fixed external deadline inside the first day would shorten the MTPD and RTO.
- A working manual process with enough capacity would lengthen the tolerable outage.
- Evidence that deposits go through a payment provider with its own outage commitments would add a supplier dependency to the map.

## 10. Approval

The admissions director (the business owner) proposes the tolerance, and the university's executive or risk committee approves it. IT supplies capability facts only. Until then, every figure here remains a proposal.
