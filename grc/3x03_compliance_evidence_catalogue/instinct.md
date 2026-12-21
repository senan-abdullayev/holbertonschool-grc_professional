# First instinct: five likely control failures

**Hypothesis log, dated 2026-12-21. UNVERIFIED.** I wrote this before reading the artifact pack or requesting any portal evidence. My only input is the project brief: the service desk manager says joiner/mover/leaver controls "always work", and Stage 2 is eight weeks away. These are guesses to be falsified, not findings.

| # | Control (ISO/IEC 27001:2022) | Hypothesis | Why I suspect it |
|---|---|---|---|
| H1 | 5.18 Access rights, 6.5 After termination | At least one **contractor** leaver kept access after their leave date. | Default HR reports usually list employees only, so contractors fall outside the leaver check. |
| H2 | 5.18, 8.2 Privileged access | A leaver's **tool-local RMM account** stayed enabled after AD/IdP disable. | The IdP disables federated logins, not local accounts inside the remote-management tool. |
| H3 | 8.13 Information backup | At least one **restore test failed** while backup jobs showed green. | Job success counters measure copying, not recoverability. |
| H4 | 5.18 (operating evidence) | Some JML tickets were closed on **undated screenshots** rather than dated system records. | Screenshots are the easy proof for a busy service desk, and they often lack capture time. |
| H5 | 8.8 Technical vulnerabilities | Some critical vulnerabilities were **not remediated within the SLA** despite a patching policy. | A policy states intent; scan history often shows ageing findings. |

## What would falsify each hypothesis

The evidence must be independent: a dated system record, not the owner's claim, a policy or a walkthrough.

| # | Falsified if… | Does NOT falsify it |
|---|---|---|
| H1 | The complete HR leaver population (employees **and** contractors, first-half period) joined to AD and IdP disable dates shows every account disabled on or before its leave date (or within the defined SLA). | An employee-only HR report; the manager saying "it always works". |
| H2 | The RMM account export lists every leaver's local account as disabled, with an actual disable date within the SLA. | The IdP disable alone; a policy line saying "all tools are deprovisioned". |
| H3 | Dated restore-test results for the period show passes for every in-scope client or system, with no unresolved failure. | Green backup-job counters; a backup policy. |
| H4 | Attachment metadata shows each ticket's evidence has a capture timestamp inside the period, tied to the same ticket and account. | Screenshots that look right but carry no date. |
| H5 | Scan exports show each critical finding closed by a re-scan dated within the SLA. | A patch policy; a single clean scan with no history. |

## How I will test them

1. Define each population first (period, systems, employee + contractor), and record the receipt ID and row count.
2. Join records by stable identifiers and keep each system's own timestamp and date granularity.
3. Treat each confirmed failure as an exception only if dated, authoritative evidence shows it. Separate real exceptions from decoys, and never pick only the failures.
4. Record every hypothesis as **confirmed, falsified or inconclusive**, with the evidence ID. I will not defend a guess against a recorded fact.
