# Transfer: two nonconformity statements for a municipal water utility

Desk exercise. The utility and every record below are **hypothetical**. No export was obtained and no real system was accessed. No Harborline or Ledgerline ID is used.

## Scope
Question: did the utility's remote access and change controls operate for its treatment-plant control system from 1 April to 30 June 2026? Out of scope: field instruments, physical security, other plants.

## Assumptions and uncertainties
- Assumed: the utility states it applies ISO/IEC 27001:2022 controls, and its contractor access policy says access ends on the contract end date.
- Uncertain: whether the exercise records are complete, whether other accounts exist outside the register, and whether the contractor was ever used after the end date.

## Criteria
ISO/IEC 27001:2022 Annex A 5.18 (access rights, removal), 8.2 (privileged access), 8.32 (change management); clause 10.2 (nonconformity). Principle: a finding needs a violated criterion and dated evidence, not a suspected cause.

## NC-1: contractor remote access not removed (Major)
- **Criterion:** policy and A.5.18: access ends at contract end.
- **Condition:** two of two contractor accounts whose contracts ended on 31 March remained enabled on 30 June.
- **Evidence:** account register extract dated 30 June; contract list showing both end dates; the full register of 14 contractor accounts was reviewed (hypothetical).
- **Impact:** former contractors could reach the plant control network.
- **Severity rationale:** Major. Two of two ended accounts, 91 days past expiry, with privileged reach. The failure repeats and defeats the removal control.
- **Verification plan:** after correction, export the full account register dated within 5 days of testing and compare it with the contract list. Retest at 90 days; pass when no account is enabled past its end date.

## NC-2: control logic changed without approval (Minor)
- **Criterion:** A.8.32: changes are approved before implementation.
- **Condition:** one of ten sampled logic changes has no approval record before its implementation date.
- **Evidence:** change tickets for the quarter (population 62, sample of 10 chosen by me with a fixed seed); the ticket shows an approval dated after the change.
- **Impact:** an unreviewed change to plant logic.
- **Severity rationale:** Minor. One instance in the sample; the other nine had approval first.
- **Verification plan:** retest a new sample of 10 from the next quarter; pass when all have approval first.

## Decision
NC-1 is **supported as Major** and NC-2 as **Minor**, subject to the uncertainties above. I do not conclude that the plant is insecure.

## Evidence that would overturn it
- NC-1: a dated contract extension for both contractors, or proof that the register extract is not the live state.
- NC-2: a pre-change approval record, or a documented emergency-change rule with later review.
- Either: evidence that my sample was not drawn from the full population.

## Limits
Hypothetical data; causes are not examined; one quarter only.
