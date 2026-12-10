# Memorandum: Security Office Structure, Accountability, and Operational Collaboration

**To:** Paolo Ricci, IT Director  
**From:** Nadia Hartmann, Head of Information Security  
**Subject:** Addressing Operational Concerns on Security Governance, RACI, and Scanner Identities  

Paolo,

Your team keeps `corvant.local` running and responds when systems fail. You are right that adding security gates or friction without operational alignment can slow delivery and blur who owns a live service. Security should not take over IT platform delivery or routine operational fixes; your team owns day-to-day system operations and restoration.

To keep delivery moving while managing risk, we can use concrete collaboration points rather than ad-hoc blockers: joint patch-window coordination (`R07`), early security review during change planning (`R02`) rather than late surprises, and clear queue routing (`Q-R15` and `Q-R02`) so operational and security tickets do not bounce between teams.

Reporting the security office inside IT creates a direct conflict of interest: IT would effectively evaluate or sign off on its own controls and risk exceptions instead of having an independent challenge function. For Corvant, that matters whenever system changes, access reviews, or security exceptions affect core logistics operations—independent second-line challenge protects both the business and IT from blind spots before issues escalate to leadership or audit.

Our authority is to challenge material risk, review controls, and escalate unresolved risks under P2 decision rights (`rights.md`) and our Three Lines setup—not to run IT's daily platforms. In `raci.csv` (and the live queues/groups applied via `RFC-P3-0003` and approved by COO Jonas Becker), each activity `R01`–`R15` has a single accountable owner and explicit queue/group ownership (`Q-R01`–`Q-R15`, `RACI-R01-A`/`R`–`RACI-R15-A`/`R`), separating first-line execution, second-line security challenge, and third-line audit (`R14`) so accountability is clearer, not muddier.

Our evidence shows why clearer attribution matters:
- Service desk records (`EVR-P3-0003`) cover 84 tickets and 252.00 handling hours across `vendor` (24 tickets, 90.00 hours), `training` (24 tickets, 72.00 hours), `incident` (24 tickets, 54.00 hours), and `access` (12 tickets, 36.00 hours).
- Phishing simulation evidence (`EVR-P3-0001`, `EVR-P3-0002`) and scanner sign-in logs (`EVR-P3-0006`, `EVR-P3-0007`) showed six shared scanner accounts (`wh-shared-01` through `wh-shared-06`) used across `SCANNER-01`–`SCANNER-06` and `SHIFT-1`–`SHIFT-3`, accounting for 12 of 19 warehouse clicks with zero reports. Moving to named shift accounts (`whop-01-s1` through `whop-06-s3`) under `RFC-P3-0006` (approved by you) preserved shift sign-ins across all six scanners and three shifts while removing shared accounts—and as `RFC-P3-0005` showed when disabling shared logins without working shift mappings rolled back, operational continuity on the floor remains a hard requirement.

**Decision / Assurance Needed Next:** Please confirm your operational sign-off on the `R02` / `R07` IT–security collaboration workflow and confirm that named shift scanner sign-ins (`whop-01-s1` through `whop-06-s3`) are operating smoothly across `SHIFT-1`–`SHIFT-3` with no fallback blockers on your side.
