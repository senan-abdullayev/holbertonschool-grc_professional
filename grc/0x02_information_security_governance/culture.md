# Culture and Behavioural Intervention Plan (`corvant.local`)

## Overview
High training completion does not prove safe operational behaviour. Across Corvant Logistics (`EVR-P3-0001`, `EVR-P3-0002`), training completion is 97%–100% across all four populations, yet phishing click rates reach 19% in Warehouse (with only 3% reporting) and 10% in Drivers, while service desk workload (`EVR-P3-0003`) totals 84 tickets and 252.00 handling hours across `access`, `incident`, `training`, and `vendor` work. Interventions below pair population-specific workflow changes with named-account attribution so behaviour can be measured reliably without disrupting operations.

---

## Population Interventions and Behaviour Metrics

### 1. Warehouse Population
* **Undesirable / Missing Behaviour & Attribution Caveat:** High simulated phishing click volume (19 clicks / 19% across 100 rows in `EVR-P3-0001`) and low reporting (3 reports / 3%), paired with 12 `access` tickets (36.00 handling hours in `EVR-P3-0003`). **Attribution caveat:** In `EVR-P3-0002`, 6 shared accounts (`wh-shared-01` through `wh-shared-06`) generate 12 of the 19 clicks (63.2%) with 0 reports, while 88 named accounts (`wh-identity-013` through `wh-identity-100`) account for 7 clicks (8.0%) and 3 reports (3.4%). In `EVR-P3-0006` and `EVR-P3-0007`, those 6 shared accounts are `enabled` and each logs sign-ins across `SHIFT-1`, `SHIFT-2`, and `SHIFT-3` (`SCANNER-01` through `SCANNER-06`), so one account identity does not represent one individual worker; P3 culture survey results must also be cross-checked for shift pressure and floor workflow factors.
* **Suitable Intervention & Workflow Fit:** Replace shared scanner identities with named shift accounts (`whop-01-s1` through `whop-06-s3` across `SCANNER-01` through `SCANNER-06` and `SHIFT-1` through `SHIFT-3`) and run short, shift-aligned micro-briefings and floor reporting prompts built around scanner workflows rather than pull-off-the-floor classroom modules that already hit 98% completion.
* **Observable Behaviour Metric:**
  * *Numerator:* Number of unique named warehouse accounts reporting a simulated phish (or not clicking a simulated phish) during the measurement window.
  * *Denominator / Test Population:* Active named warehouse scanner/user accounts in the targeted test cohort (excluding retired shared identities).
  * *Measurement Interval:* Monthly campaign cycle (`2027-01` through `2027-12` cadence).
  * *Accountable Owner:* `Head of Information Security (Nadia Hartmann)` (with `Warehouse manager` and `Security office (second line)` per RACI `R08`/`R10`).
  * *Target / Direction:* Decrease named-account phishing click rate and increase phishing report rate above the baseline 3% warehouse report rate.
* **Review Point:** Evaluate after two monthly cycles (or one quarterly review) against baseline; modify messaging/shift timing if report rate fails to rise, or stop/adjust if warehouse scan throughput or queue delays degrade.

### 2. Drivers Population
* **Undesirable / Missing Behaviour & Attribution Caveat:** Elevated phishing click rate (6 clicks / 10% across 60 rows in `EVR-P3-0001`, `EVR-P3-0002`) alongside 24 `incident` tickets (54.00 handling hours in `EVR-P3-0003`), despite 20% reporting (12 reports) and 97% training completion. **Attribution caveat:** Mobile/on-route conditions and dispatch/delivery schedules may affect when messages are read or reported; link to P3 culture survey responses for field/route communication barriers.
* **Suitable Intervention & Workflow Fit:** Deliver concise, mobile/route-friendly reporting cues and realistic delivery/dispatch scenario checks tailored to how drivers check messages between stops, avoiding long classroom training that does not match mobile work.
* **Observable Behaviour Metric:**
  * *Numerator:* Simulated phishing reports submitted by Drivers accounts (and/or risky link clicks in Drivers).
  * *Denominator / Test Population:* Active Drivers population targeted in each simulation wave (60 baseline recipients in `EVR-P3-0001`).
  * *Measurement Interval:* Monthly campaign cycle.
  * *Accountable Owner:* `Head of Information Security (Nadia Hartmann)`.
  * *Target / Direction:* Reduce Drivers phishing click rate below the 10% baseline while sustaining or increasing the 20% reporting rate.
* **Review Point:** Review at the end of the next quarter (3 monthly waves); modify scenarios if click rate stays at or above 10% or if route friction is reported.

### 3. Office Population
* **Undesirable / Missing Behaviour & Attribution Caveat:** Ongoing simulated phishing clicks (4 clicks / 7% across 60 rows in `EVR-P3-0001`, `EVR-P3-0002`) with 20% reporting (12 reports) and 97% training completion, alongside 24 `training` tickets (72.00 handling hours in `EVR-P3-0003`). **Attribution caveat:** High completion (97%) shows course attendance, not consistent verification before clicking links or handling urgent administrative/supplier requests; incorporate P3 culture survey findings on workload and urgency norms.
* **Suitable Intervention & Workflow Fit:** Introduce targeted, role-relevant phishing simulations (e.g., invoice/administrative lures) paired with just-in-time reporting prompts rather than repeating generic completion modules.
* **Observable Behaviour Metric:**
  * *Numerator:* Office accounts that report simulated phishing emails without clicking.
  * *Denominator / Test Population:* Active Office population included in the campaign (60 baseline recipients in `EVR-P3-0001`).
  * *Measurement Interval:* Monthly campaign cycle.
  * *Accountable Owner:* `Head of Information Security (Nadia Hartmann)`.
  * *Target / Direction:* Lower Office click rate below 7% and raise safe reporting rate above 20%.
* **Review Point:** Review after one quarter (3 monthly cycles); adjust lure themes or reporting workflow if click reduction stalls.

### 4. IT Population
* **Undesirable / Missing Behaviour & Attribution Caveat:** Even with 100% training completion and 20% reporting (12/60), IT still recorded 2 phishing clicks (3% in `EVR-P3-0001`, `EVR-P3-0002`) and generated 24 `vendor` tickets accounting for 90.00 handling hours—the largest single share of service desk effort (35.71% of 252.00 hours in `EVR-P3-0003`). **Attribution caveat:** Small click count (2) limits statistical precision, and `vendor` ticket hours reflect operational/vendor workflows that must be checked against the P3 culture survey and privileged/vendor governance controls.
* **Suitable Intervention & Workflow Fit:** Pair technical/admin-focused phishing exercises with tighter vendor/change intake checks and role-specific review of privileged/supplier access requests so IT operational speed does not bypass security verification.
* **Observable Behaviour Metric:**
  * *Numerator:* IT accounts reporting simulated phishing/social-engineering lures (and/or compliant handling of privilege/vendor requests).
  * *Denominator / Test Population:* Active IT population in scope (60 baseline recipients in `EVR-P3-0001`).
  * *Measurement Interval:* Monthly phishing cycles and quarterly operational review.
  * *Accountable Owner:* `Head of Information Security (Nadia Hartmann)` (with `IT Director (Paolo Ricci)` on first-line operational coordination).
  * *Target / Direction:* Drive IT click rate toward 0% while maintaining >=20% reporting and reducing avoidable vendor-handling rework.
* **Review Point:** Review quarterly; modify exercises or vendor intake steps if clicks recur or vendor rework hours do not improve.

---

## Shared Warehouse Scanner Identities: Reconciliation and Safe Migration

### 1. Reconciliation to Devices, Shifts, and Business Workflow
* In `EVR-P3-0002`, six shared accounts (`wh-shared-01` through `wh-shared-06`) carry 12 of 19 warehouse clicks (63.2%) with zero reports.
* In `EVR-P3-0006` and `EVR-P3-0007`, all six accounts (`wh-shared-01` through `wh-shared-06`) are `enabled` and account for 18 sign-in events across `SCANNER-01` through `SCANNER-06` and `SHIFT-1`, `SHIFT-2`, and `SHIFT-3` (3 sign-ins per account/device, spanning `SHIFT-1` through `SHIFT-3`). Because each shared account is used across multiple shifts, a scanner sign-in cannot be assumed to map one-to-one to a single person without checking shift/named sign-in records.
* Post-migration verification (`RFC-P3-0006`, approved by `IT Director (Paolo Ricci)`) confirms all 18 simulated named shift sign-ins (`whop-01-s1` through `whop-06-s3` across `SCANNER-01` through `SCANNER-06` and `SHIFT-1` through `SHIFT-3`) succeeded, with no shared accounts left enabled and no accounts used across more than one shift.
* **Workflow to preserve:** Handheld barcode scanning for receiving, picking, packing, and dispatch across `SHIFT-1`, `SHIFT-2`, and `SHIFT-3` must remain uninterrupted so warehouse floor operations continue without lockouts or shift stoppages.

### 2. Transition Plan, Sequencing, Rollback, Support, and Verification
* **Phased Sequencing:**
  1. Reconcile `wh-shared-01` through `wh-shared-06` against `SCANNER-01` through `SCANNER-06` and `SHIFT-1` through `SHIFT-3` sign-in history (`EVR-P3-0006`, `EVR-P3-0007`) and provision named shift accounts (`whop-01-s1` through `whop-06-s3`).
  2. Route the `Replace shared warehouse scanner accounts` change request to `IT Director (Paolo Ricci)` for approval per P2 `rights.md` and P3 decision rights before applying the cutover.
  3. Replace shared accounts with one named account per shift worker across `SCANNER-01` through `SCANNER-06` and `SHIFT-1` through `SHIFT-3` and disable shared fallback logins without blocking active shift scanning.
* **Rollback:** If named scanner sign-ins fail on a device or shift and interrupt floor scanning (as observed when shared logins are disabled without working shift mappings), revert the affected device/shift mapping or restore approved fallback access under `IT Director (Paolo Ricci)` so shift operations resume immediately.
* **Operational Support:** Provide clear named-account sign-in guidance for `SHIFT-1`, `SHIFT-2`, and `SHIFT-3`, shift-lead floor support, and service desk escalation (`Q-R09` / `Q-R15`) during cutover.
* **Post-Change Verification:** After applying the change, pull fresh `Warehouse system: scanner sign-ins` evidence (`Account list` and `Sign-ins with device and shift`) and check `Check my lab` to verify that zero `wh-shared-*` accounts remain enabled, named shift sign-ins (`whop-01-s1` through `whop-06-s3`) succeed across devices/shifts, and warehouse operations continue to function.
