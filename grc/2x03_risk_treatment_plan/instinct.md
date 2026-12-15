# First Instinct: Spend Half

**Status: UNVERIFIED.** This was written before I opened the option data (`treatment_options.csv`), the budget, delegation, insurance or calendar documents (D02 to D05), or any portal evidence. The three priorities below are hypotheses. I know only what the project brief states: ten proposals cost about twice the EUR 600,000 budget, an insurance quote carries a warranty Oriana does not yet meet, and the operations director refuses to accept residual risk.

I have not named any individual proposal (T01 to T10), because I have not read what they are. The priorities are categories of treatment.

## 1. Three provisional priorities

| Rank | Provisional priority | Why my instinct puts it here |
|---|---|---|
| 1 | **Strong authentication (MFA) enforced for privileged admin and remote-access accounts** | The brief says the insurance warranty is not met, and MFA is the condition the brief points to. Stolen credentials on these accounts are a common route to a serious incident. It is also likely to protect the policy itself, so it may do double duty. |
| 2 | **Tested recovery capability for the payment and trading systems** | In the earlier Oriana analysis, a successful backup job did not prove recovery, and the only timed restore was slower than the business needed. Insurance pays money, but it does not restore trading. I expect recovery to protect the largest consequences. |
| 3 | **Detection and response capability for the same critical systems** (monitoring, alerting, incident handling) | If prevention fails, earlier detection limits the damage. It may overlap with other proposals, so its value after overlap needs checking, not its advertised benefit. |

These rankings are a starting point for discussion. They are not a funded plan. Together they would probably cost much less than the full EUR 1.2M, which leaves room for the retained-risk decision.

## 2. What information would change each choice

| Priority | Would change if I learned that... |
|---|---|
| 1. MFA | The identity data shows MFA is already enforced, not just registered, for both groups. The warranty condition covers a different control, or a wider population, than I assumed. The cost is far higher than the benefit. The change cannot be approved and applied before policy inception. |
| 2. Recovery | A second timed restore meets the business RTO. Recovery proposals overlap heavily with something already funded. The lead time is longer than the window before peak, so the benefit arrives too late. The business impact analysis shows the loss from long outages is smaller than I assumed. |
| 3. Detection and response | The business case shows it overlaps with another proposal, so the combined benefit is much less than the sum. The existing monitoring already covers the critical systems. It needs staff the company cannot hire in time. |

In every case I would change my mind if the evidence contradicts my guess. I would not defend an instinct against a recorded fact.

## 3. Who can accept unfunded residual risk

Whatever is not funded does not disappear. It becomes **retained risk**, and someone with authority has to accept it knowingly.

- The authority depends on the **delegation document (D03)**, which I have not read. From the project brief, the pattern is: service executives accept within their delegation, the CFO accepts major exposures, and the committee accepts exceptions to risk appetite. The CRO owns the method but does not accept the risk.
- The **operations director** has said they refuse to accept residual risk. That statement is not an acceptance, and a refusal does not make the risk go away. If a treatment is unfunded, the risk is still there, and the person with the right authority must accept it in writing.
- An approval that comes from someone beyond their tier is **pending**, not approved.
- **Proposed** acceptance and **authorised** acceptance are different things. I will record which one each decision is.

## 4. Why an insurance quote alone cannot prove reduced exposure

1. **It is a quote, not a bound policy.** It promises nothing until the conditions are met and the policy starts.
2. **It transfers some financial loss. It does not reduce the chance or the operational effect of an incident.** Stores can still stop selling, and customers and reputation are still harmed.
3. **It carries conditions.** The brief says Oriana does not yet meet a warranty. If the condition is not met, cover may be refused or reduced when it is needed.
4. **It usually has exclusions, sublimits and waiting periods.** The headline amount rarely equals what would actually be paid.
5. **It says nothing about how the control works in practice.** Whether the condition is met has to be shown from live evidence, not from an insurer's wording or an intention to comply.

So insurance shares some of the financial risk. It does not replace the treatments, and it does not prove the exposure has fallen.

## 5. What I would do next

1. Read the budget, delegation, insurance and calendar documents, then the option data.
2. Request the identity evidence for the full populations, and treat registration and enforcement as different things.
3. Check the overlap between proposals before adding any benefits together.
4. Record who has authority to accept each piece of retained risk.
