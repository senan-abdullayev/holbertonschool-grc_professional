# Corvant Logistics (`corvant.local`) — December 2027 Board Review Pack

**Prepared for:** CEO Marten Vos and the Board of Directors (`P4-D04`, 2 December 2027)  
**Evidence Basis:** Run `RUN-2027-7BC30EF4` (`approved-cut fallback`, SHA-256 `7bc30ef44240debf847c426c2108bd8e2ec49a28bb50f209e0d96e27ebd12a62`), exports `EVR-P4-0001.csv`–`EVR-P4-0005.csv`, P4 pack `P4-D01`–`P4-D04` & `2028_investment_options.csv`, and `cut.md` (€760,000 ceiling), `rights.md`, and `raci.csv`.

---

## 1. Executive Assessment

During 2027 under `RUN-2027-7BC30EF4` (`approved-cut fallback`), Corvant Logistics improved visibility across access reviews, backup/restore testing, and phishing simulations, while exposing operational gaps in deferred or narrowly scoped controls[cite: 3, 5, 17]. Backup jobs succeeded (`30/30` = `100.00%`), but three of nine restore tests failed (`RESTORE-07`–`RESTORE-09` on `SYS-07`–`SYS-09`), three of nine review-required systems (`SYS-03`, `SYS-06`, `SYS-09`) lacked a recorded 2027 review, December patch compliance fell to `74.29%` (`26/35`) with five of 40 inventoried assets excluded monthly, and phishing reporting reached `13.57%` (`38/280`) across simulation records[cite: 5].

Key unknowns remain[cite: 5, 16]. `EVR-P4-0002.csv` omits asset IDs for the five monthly `out_of_scope_exception` exclusions, `EVR-P4-0004.csv` lacks recovery time or point durations, and Arkwell Automation's 17 October 2027 breach notice (`COR-2027-ARK-01`, `EV-2027-001`) has not been shown to have compromised Corvant systems or data[cite: 5, 16]. The board should act on these findings because unreviewed systems, failed restores, excluded patch assets, and weak reporting affect operational continuity and auditability under the €500,000 2028 improvement envelope[cite: 5, 14, 15].

---

## 2. Six Governance Measures

Details are in `metrics.csv` and `values.csv`:

* **`MET-01` — In-scope patch compliance (`KPI`)**: `74.29%` (`26/35`) in `2027-12`, down from `85.71%` (`30/35`) in `2027-01` and `88.57%` (`31/35`) in `2027-03`, `2027-06`, and `2027-09` (`355/420` = `84.52%` across 2027) (`EVR-P4-0002.csv`). Target `>=95.0%`, alert `<85.0%`; source `monitoring` (`EVR-P4-0002.csv`); population is `35` in-scope assets per month out of `40` inventoried assets (`5` excluded under `out_of_scope_exception`); owner IT Director Paolo Ricci and Head of IS Nadia Hartmann (`P4-D03`). Implication: in-scope patch performance dropped below `<85.0%` by year-end[cite: 5, 15].
* **`MET-02` — Patch population coverage (`KRI`)**: `87.50%` (`35/40` inventoried assets in scope) each month `2027-01`–`2027-12` (`420/480` asset-months), flat across 2027 (`EVR-P4-0002.csv`). Target `>=95.0%`, alert `<90.0%`; source `monitoring` (`EVR-P4-0002.csv`); population is all `40` monthly inventoried assets (`35` in-scope, `5` excluded); owner Paolo Ricci and Nadia Hartmann (`P4-D03`). Implication: five inventoried assets (`12.50%`) stay outside in-scope patch tracking every month, breaching `<90.0%`[cite: 5, 15].
* **`MET-03` — Systems with timely access review (`KPI`)**: `66.67%` (`6/9` systems with `reviewRequired=true` completed in 2027; `completedAt` `2027-11-01`–`2027-11-08` on `SYS-01`, `SYS-02`, `SYS-04`, `SYS-05`, `SYS-07`, `SYS-08`; `SYS-03` [critical], `SYS-06` [standard], and `SYS-09` [standard] show `no review recorded in period`) (`EVR-P4-0003.csv`). Target `100.0%`, alert `<90.0%`; source `service desk` (`EVR-P4-0003.csv`); population is all `9` review-required systems (`SYS-01`–`SYS-09`), retaining unreviewed systems in the denominator; owner Nadia Hartmann and Security Office (`P4-D03`). Implication: three review-required systems—including critical `SYS-03`—lack a 2027 review[cite: 5, 15].
* **`MET-04` — Backup job success (`KRI`)**: `100.00%` (`30/30` backup jobs with `result='success'`, `BACKUP-001`–`BACKUP-030` in October 2027) (`EVR-P4-0004.csv`). Target `100.0%`, alert `<98.0%`; source `backup platform` (`EVR-P4-0004.csv`); population is all `30` recorded 2027 backup job rows across `SYS-01`–`SYS-09`; owner Paolo Ricci (`P4-D03`). Implication: job completion alone does not confirm data restoration[cite: 5, 15].
* **`MET-05` — Restore validation success (`KPI`)**: `66.67%` (`6/9` restore tests with `result='passed'`, `RESTORE-01`–`RESTORE-06` on `2027-11-01`–`2027-11-06`; `RESTORE-07`–`RESTORE-09` on `SYS-07`–`SYS-09` failed on `2027-11-07`–`2027-11-09`) (`EVR-P4-0004.csv`). Target `>=90.0%`, alert `<80.0%`; source `restore_tests` (`EVR-P4-0004.csv`); population is all `9` recorded 2027 restore test rows (`RESTORE-01`–`RESTORE-09`), including failures; owner Paolo Ricci (`P4-D03`). Implication: tested recovery fell below `<80.0%`, with `SYS-07`–`SYS-09` failing despite successful backup jobs[cite: 5, 15].
* **`MET-06` — Phishing reporting ratio (`KPI`)**: `13.57%` (`38/280` simulation rows with `reported=true` across `2027-01`–`2027-12`; `8.00%` [`8/100`] in Warehouse vs. `16.67%` [`10/60`] each in Drivers, IT, and Office; overall click rate `8.21%` [`23/280`]) (`EVR-P4-0005.csv`). Target `>=50.0%`, alert `<25.0%`; source `phishing` (`EVR-P4-0005.csv`); population is all `280` campaign-account simulation rows (`60` Drivers, `60` IT, `60` Office, `100` Warehouse); owner Security Office and COO Jonas Becker for warehouse operations (`P4-D03`). Implication: weak reporting—especially in Warehouse (`8/100`)—delays early threat detection[cite: 5, 15].

---

## 3. Three Green-Slide Corrections

January 2027's unverified green slide masked risk in three ways[cite: 17]:

1. **Patch status ("Green: 96% compliant"):** Omitted out-of-scope and non-reporting assets from the displayed denominator (`P4-D01`). Reconciled 2027 records show `87.50%` (`35/40`) population coverage (`5` monthly `out_of_scope_exception` exclusions) and `74.29%` (`26/35`) in-scope compliance in December 2027 (`84.52%` across 2027) (`EVR-P4-0002.csv`)[cite: 5, 17].
2. **Access review ("Green: 90 completed reviews"):** Reported review acts rather than systems completing a review (`P4-D01`). In 2027, `6/9` (`66.67%`) review-required systems completed a review, leaving `SYS-03`, `SYS-06`, and `SYS-09` with no recorded review (`EVR-P4-0003.csv`)[cite: 5, 17].
3. **Backup resilience ("Green: 99% successful backup jobs"):** Used job completion as a proxy for recovery without showing restore-test pass rates (`P4-D01`). While `30/30` (`100.00%`) backup jobs succeeded, only `6/9` (`66.67%`) restore tests passed (`3/9` failed) (`EVR-P4-0004.csv`)[cite: 5, 17].

---

## 4. Year-One Consequences & Decision Traceability

In `RUN-2027-7BC30EF4` (`approved-cut fallback`), `CV-I01`–`CV-I07` and `CV-I09` were funded while `CV-I08`, `CV-I10`, `CV-I11`, and `CV-I12` were deferred against the `cut.md` (€760,000) baseline[cite: 3]. Four events appear in `EVR-P4-0001.csv`[cite: 5]:

* **`EV-2027-001` (`2027-10-17T11:00:00Z`, `service desk (security incident)`):** Arkwell supplier breach notice received and Corvant impact investigation opened (`EVR-P4-0001.csv`, `P4-D02`). Relates to supplier access governance (`CV-I05`, funded in fallback) and incident reporting/exercise (`CV-I06`, funded in fallback) relative to `cut.md`, but opening an investigation does not prove compromise of `corvant.local`[cite: 3, 5, 16].
* **`EV-2027-002` (`2027-10-19T09:00:00Z`, `service desk`):** Shared warehouse attribution investigation delayed (`EVR-P4-0001.csv`). Aligns with deferred warehouse account attribution (`CV-I08`), even with `CV-I03` and `CV-I04` funded in fallback; timing two days after `EV-2027-001` does not prove Arkwell caused the delay[cite: 3, 5].
* **`EV-2027-003` (`2027-10-20T09:00:00Z`, `monitoring`):** Persistent patch reporting scope exclusions (`EVR-P4-0001.csv`), consistent with `5` monthly exclusions and `74.29%` December compliance (`EVR-P4-0002.csv`). Aligns with deferred vulnerability reporting and remediation (`CV-I10`), without proven causation from `EV-2027-001` or `EV-2027-002`[cite: 3, 5].
* **`EV-2027-004` (`2027-10-21T09:00:00Z`, `phishing platform`):** Weak phishing reporting behaviour (`EVR-P4-0001.csv`), matching `13.57%` (`38/280`) reporting (`EVR-P4-0005.csv`). Aligns with deferred awareness behaviour programme (`CV-I11`), not proven causation from Arkwell's notice[cite: 3, 5].

---

## 5. Third-Party Exposure: Arkwell Automation

On 17 October 2027 (`COR-2027-ARK-01`, `EV-2027-001`), Arkwell Automation notified customers of a supplier breach, prompting Corvant to review warehouse integration dependencies, supplier remote access, and dispatch continuity (`EVR-P4-0001.csv`, `P4-D02`)[cite: 5, 16]. The records establish the supplier breach notice, opened investigation, warehouse integration dependencies, and concurrent warehouse attribution and reporting gaps (`EV-2027-002`, `EV-2027-004`, `EVR-P4-0005.csv`), but do not establish Corvant data exfiltration, `corvant.local` system compromise, or causal attribution of internal gaps to Arkwell (`P4-D02`)[cite: 5, 16].

---

## 6. Requested Board Decisions

Under `rights.md`, `raci.csv`, `P4-D03`, `P4-D04`, and `2028_investment_options.csv`:

* **Management under existing authority:** Direct Paolo Ricci to remediate failed restore tests on `SYS-07`–`SYS-09`, improve in-scope patching (`MET-01`), and verify `out_of_scope_exception` items (`MET-02`); direct Nadia Hartmann and the Security Office to close missing reviews on `SYS-03`, `SYS-06`, and `SYS-09` (`MET-03`); direct the Security Office and Jonas Becker to address warehouse reporting gaps (`MET-06`) and finish technical impact checks for `COR-2027-ARK-01` (`EV-2027-001`, `P4-D02`, `P4-D03`)[cite: 5, 15, 16]
* **Authorised risk acceptance:** Decide which residual exposures receive formal written acceptance by accountable executives under `rights.md` and `P4-D03` for unreviewed systems (`SYS-03`, `SYS-06`, `SYS-09`), failed restore tests (`SYS-07`–`SYS-09`), excluded patch assets (`5/40` monthly), and deferred 2028 options (`2028_investment_options.csv`, `P4-D04`)[cite: 5, 12, 14, 15]
* **Board oversight:** Approve the 2028 improvement plan within the €500,000 ceiling (`P4-D04`, `2028_investment_options.csv`)—respecting prerequisites such as `Y28-01` (€105,000) before `Y28-02` (€120,000), `Y28-07` (€100,000), or `Y28-08` (€145,000)—and track quarterly results across `MET-01`–`MET-06` (`P4-D03`, `P4-D04`)[cite: 12, 14, 15]
