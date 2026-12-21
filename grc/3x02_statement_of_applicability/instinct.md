# First Instinct: Exclude Ten Controls

**Status: UNVERIFIED.** I wrote this before I opened the artifact pack (D01 to D05, `soa_blank_template.csv`, `consultant_draft_soa.csv`), before I reopened P1 `obligations.csv` / `scope.md` or the P2 ISMS documentation map, and before I requested any portal evidence. I know only what the project brief says: Harborline Managed Services is a managed-service provider (MSP), a stage 1 certification audit is booked, a consultant's draft SoA excludes controls whose risks "appear remote", and the auditor disputes two decisions.

The ten exclusions below are **hypotheses to be tested**. They are not SoA decisions. Each one has a question that could prove it wrong and the source most likely to do so. Control identifiers are the ISO/IEC 27001:2022 Annex A identifiers; titles are short references only, not the standard's text.

## 1. Ten provisional exclusions

| # | Control (2022) | Why my instinct excludes it | Why I am uncertain |
|---|---|---|---|
| 1 | **5.23** Information security for use of cloud services | An MSP may run client services on its own or the client's infrastructure, so I might think "we do not consume cloud ourselves". | The brief says cloud resources exist across several accounts, including a billing-only account. If Harborline pays for any cloud service, this exclusion is probably wrong. This is the weakest of the ten. |
| 2 | **7.4** Physical security monitoring | A small, mostly remote MSP may have no data centre of its own, only an office. | Client equipment, backup media or a server room (HARBOR-SRV01 runs somewhere) may sit in Harborline premises. |
| 3 | **7.6** Working in secure areas | If there are no secure areas, there are no rules for working in them. | Any room holding servers, network gear or backup media is a secure area, whatever it is called. |
| 4 | **7.10** Storage media | Backups may be cloud-only, with no removable media. | Backup jobs and restore tests are in scope. Laptops, exported disks or offsite copies all count as media. |
| 5 | **8.11** Data masking | Masking is usually a development or analytics control, and an MSP may not run either. | Client contracts or GDPR obligations may require pseudonymised data in support tickets, logs or test restores. |
| 6 | **8.25** Secure development life cycle | An MSP operates services; I assume it does not build software. | MSPs often write automation scripts, portals and integrations, and the service desk portal itself may be in-house. |
| 7 | **8.28** Secure coding | Same reason as 8.25: no product development. | Same doubt: scripts and tooling are code. If any code reaches production, this applies. |
| 8 | **8.30** Outsourced development | If nothing is developed, nothing is outsourced. | Harborline may pay a supplier or contractor to build or customise tools. A consultant writing the SoA shows outsourcing is normal here. |
| 9 | **8.31** Separation of development, test and production environments | No development means no separate environments. | Cloud accounts are often split by environment (dev/test/prod). The account list may show this directly. |
| 10 | **8.33** Test information | No testing means no test data. | Restore tests are tests. If production backups are restored into a test location, real client data becomes test information. |

## 2. What could overturn each exclusion

| # | Control | Falsifiable question | Contrary sources that could overturn it |
|---|---|---|---|
| 1 | 5.23 | Does Harborline pay for, or depend on, any cloud service in any account, including the billing-only one? | Full cloud export across **all** billed accounts (not the default service-only view); P1 `obligations.csv` (client contracts, NIS2 supply-chain duties for MSPs); P1 `scope.md`; D01 treatment plan. |
| 2 | 7.4 | Are there premises in scope holding servers, network equipment or media? | P1 `scope.md` (sites and locations); D02 current practice; client contracts requiring physical controls. |
| 3 | 7.6 | Is any area in scope restricted because it holds information-processing equipment? | P1 `scope.md`; D02; P2 ISMS documentation map (a physical-security procedure would imply secure areas exist). |
| 4 | 7.10 | Are backups, laptops or exports ever written to media Harborline controls? | Backup jobs and restore-test evidence; D02; client contracts on data return/destruction. |
| 5 | 8.11 | Does any obligation require personal or client data to be masked or pseudonymised? | P1 `obligations.csv` (GDPR, client DPAs); D01; directory and service-desk records showing real data in tickets. |
| 6 | 8.25 | Does Harborline write or maintain any software, script or integration used in service delivery? | D02 current practice; service-desk change records; cloud resource inventory (code pipelines, functions). |
| 7 | 8.28 | Same as 8.25: is any in-house code deployed to production or client systems? | Same sources as 8.25. |
| 8 | 8.30 | Is any development or customisation done by a third party under contract? | Supplier register / P1 obligations; D01; D03 consultant draft (its own rationale may reveal suppliers). |
| 9 | 8.31 | Do cloud accounts or systems show separate dev/test/prod environments? | Full cloud export (account names and tags); D02; change-request records. |
| 10 | 8.33 | Are production backups or client data used in restore tests or other testing? | Restore-test evidence (where data is restored and who can see it); D02; client DPAs in `obligations.csv`. |

In each case I will change my mind if a recorded fact contradicts my guess. I will not defend an instinct against evidence.

## 3. Rules I will apply when testing these

1. **Obligation beats risk appetite.** If a law, contract or client requirement in P1 `obligations.csv` needs a control, it stays applicable even if risk treatment alone suggests exclusion.
2. **Observed systems beat assumptions.** If the live systems show the activity exists (cloud spend, code, media, test restores), the control is applicable, whatever the consultant wrote.
3. **Full population first.** For 5.23, I must request the cloud evidence across every billed account. The default view omits the billing-only account, so a "no cloud" conclusion from it would be incomplete.
4. **Applicable is not implemented.** Overturning an exclusion makes a control applicable. Whether it is implemented is a separate field, and it needs dated operating evidence, not a policy.
5. **"The consultant signed it" is not a rationale.** Every final exclusion needs a named owner, a typed reason, a decision date and a review date.

## 4. What I will do next

1. Reopen P1 `obligations.csv` and `scope.md`, and the P2 ISMS documentation map.
2. Read D01 to D05 and compare the consultant's exclusions with this list.
3. Request full-population portal evidence (cloud across all 18 billed accounts, service desk, directory, backup and restore) and record each EVR-P3 receipt.
4. Keep, overturn or revise each of the ten exclusions with a cited source.
