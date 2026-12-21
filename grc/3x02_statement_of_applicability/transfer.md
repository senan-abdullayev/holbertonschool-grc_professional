# Transfer: three proposed exclusions for a wholly remote software business

This is a desk exercise with no lab access, and no evidence was obtained. All facts below are **assumptions** to be verified.

## Scope and assumptions

- **Organisation:** a fictional SaaS vendor with about 60 staff, all working from home, and no offices. It builds its product in-house and runs it entirely on one public cloud (IaaS + managed databases). Its enterprise customers' contracts require ISO/IEC 27001 certification, security terms and breach notice.
- **ISMS scope (Clause 4.3):** product development, cloud operations and support. Customer contracts are requirements of interested parties (Clauses 4.2 and 6.1.3).
- **Uncertainties:** whether any staff or contractors work from shared spaces or a datacentre; whether any code is written by contractors; what the customer contracts actually require.
- **Method (Clause 6.1.3 b–d):** compare the risk treatment against Annex A, then justify each exclusion by risk, obligation and business context, never by "not budgeted" or "the provider handles it".

## Decision 1: 7.4 Physical security monitoring. **Exclusion accepted (provisional)**

- **Proposal:** "We have no premises."
- **Principle:** physical controls apply to premises in scope. The cloud provider's datacentre is a supplier matter, covered under 5.19–5.23 through its assurance reports.
- **Decision:** excluded, reason type business. The related controls stay applicable: 7.9 (assets off-premises), 7.7 (clear desk and screen) and 6.7 (remote working) cover home working.
- **What would overturn it:** a lease, a co-working contract, an on-site server or network room, or a customer clause that requires monitored premises.

## Decision 2: 5.23 Information security for use of cloud services. **Exclusion rejected**

- **Proposal:** "The cloud provider is certified, so security is theirs."
- **Principle:** under shared responsibility, identity, configuration, data protection and exit remain the customer's job. Relying on a certified provider is a reason to apply 5.23, not to drop it.
- **Decision:** applicable, reason type risk + obligation. Implementation status unknown until evidence exists.
- **Evidence to request:** an export of all cloud accounts and subscriptions, reconciled against billing so that no account is missed (including billing-only and sandbox accounts); the provider's assurance report; and configuration baselines.
- **What would overturn it:** nothing realistic while the product runs on cloud. Exclusion would need the service to leave the cloud entirely.

## Decision 3: 8.30 Outsourced development. **Exclusion rejected (uncertain)**

- **Proposal:** "All code is written in-house."
- **Principle:** an exclusion needs positive evidence that the activity is absent, and an assertion is not enough. Software firms often use contractors or agencies for features, mobile apps or penetration-test fixes.
- **Decision:** applicable, reason type risk, until proven otherwise. Status: not evidenced.
- **Evidence that would overturn it:** a supplier list and accounts-payable records showing no development vendors, plus repository contributor lists showing only employees, both for the last 12 months. If confirmed, re-decide at the next SoA review with a dated review.

## Transferable lessons

1. Request the **full population** (every billed account and supplier) before accepting "we don't use X".
2. **Obligations override risk appetite.** A contract clause can make a control applicable even when the risk seems low.
3. **Applicable ≠ implemented.** Record status separately, backed by dated operating evidence, not policies.
4. Every exclusion has a named owner, a decision date, a review date and an overturning condition.
