# Audit plan: Ledgerline Payments, pre-surveillance internal audit

Sources: pack D01 to D05 (sha256 in README.md). No portal evidence examined when this was written. All data is fictional.

## Scope and criteria
- **Auditee:** Ledgerline Payments, ISO/IEC 27001 certified; surveillance in six weeks (D01).
- **In scope:** processes Ledgerline operates, including its own service desk records, tested against ISO/IEC 27001:2022 (clause 9.2 internal audit, 10.2 nonconformity and corrective action, and the controls Ledgerline states it applies).
- **Method:** ISO 19011 and ISO/IEC 27007 audit guidance; evidence methods examine, interview, test (NIST SP 800-53A). Rules in D05: a nonconformity needs a violated criterion; an observation has no proven violation; an assertion is not support.
- **Out of scope:** any change to auditee systems. All work is read-only.

## Independence threat
I am employed by Harborline, which provides Ledgerline's backup monitoring and endpoint support and directly operates some IT processes (D04). Auditing those would be **self-review**.

**Safeguards**
1. **Carve-out:** Harborline-operated controls are not graded by me. I record them as a scope limitation and hand them to a separate qualified reviewer outside Harborline's delivery line.
2. **Operator test:** each sampled record is classed Ledgerline-operated or Harborline-operated from the contract and the record. If unclear, it is treated as Harborline-operated until confirmed.
3. **Personnel:** I have not designed, operated or approved the audited controls; my P3 and P4 work concerns Harborline only. A written independence declaration goes in the file.
4. **No fee or advice:** no remediation advice on auditee systems, and no request to change them is accepted.

## Audit windows
Six weeks to surveillance:
- Weeks 1 to 2: evidence requests, sampling, interviews.
- Week 3: testing and findings.
- Week 4: closing meeting and report.
- Weeks 5 to 6: Ledgerline's corrections and corrective-action plan.
Each test period is the first and last date shown on its export receipt. Samples come from the period in which the control is claimed to operate.

## Sampling approach
- **Frame:** I define it from the portal exports (case records across both source systems; the ticket evidence population). Frame size and receipt ID are recorded in README.md at Task 3.
- **Rule:** written down before selecting, with a fixed seed or interval, covering both source systems and the full period, so anyone can repeat it.
- **Auditee-curated samples** (the three tickets the Operations Head offered, D03) are compared with my selection but never substitute for it.
- **Limits** are stated: sample results cannot be extended to the population.

## Risk basis
Prior audit signals (D02): delayed evidence collection, unclear local-account disablement oversight, insufficient restore records. These direct effort; they are not evidence of current nonconformity. Interview claims (D03: leaver tickets closed promptly, alerts always reviewed, quarterly risk committee) are leads to test with dated records.

## Confidentiality
Records are used only for this audit. Reports cite IDs, timestamp and population, not copied records. Ledgerline and Harborline material stay separate.

## Resources
Portal read-only access (evidence requests, interviews), the pack, ISO/IEC 27001:2022, and working papers (checklist.csv, findings.csv).

## Decision gate
| Trigger | Action | Decided by |
|---|---|---|
| Harborline-operated control selected | Recuse; reassign to independent reviewer | Audit lead and Ledgerline sponsor |
| No qualified independent reviewer is available | State a scope limitation; give no assurance on that control | Ledgerline sponsor |
| Request to change or repair auditee systems | Decline; record the request | Auditor |
| Only auditee-curated records supplied | Escalate; request a full population | Audit lead |
| Pressure to change a grade | Escalate to sponsor; record it | Auditor |
