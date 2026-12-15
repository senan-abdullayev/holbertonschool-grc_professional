# BIA Interview Guide: Process Owners

**Purpose:** Gather each owner's account of how long their process can stop and what happens as time passes. The answers are claims to be tested later against recorded evidence. They are not findings.

**Audience for this guide:** the interviewer (cyber risk analyst).

## 1. Interviewees

| # | Process owner | Process |
|---|---|---|
| 1 | Operations director (or head of store operations) | Store payments, including gift cards |
| 2 | E-commerce owner | Online ordering and click-and-collect |
| 3 | Marketing / customer owner | Loyalty |
| 4 | Supply chain owner | Warehouse fulfilment |
| 5 | Finance / HR owner | Payroll |

Use the same ten questions with every owner. Replace `[process]` with the owner's process.

## 2. Ground rules for the interviewer

1. Ask open questions. Do not suggest a number, a unit, or an expected answer.
2. Do not mention figures from other owners, from documents, or from my own estimates.
3. Ask for examples and past events, not opinions only.
4. Record the owner's words and keep them separate from any measured data.
5. Do not argue with an answer in the room. Note it, and test it afterwards.
6. Ask each owner for evidence they can point to, such as a report, incident or date, so claims can be traced.
7. Make clear that the owner is describing the business need. IT will separately say what is technically feasible.
8. Close by reading back what you recorded and asking for corrections.

## 3. The ten questions

| # | Topic | Question |
|---|---|---|
| 1 | Process and volume | Please describe what `[process]` does on a normal trading day, and what volume it handles (for example transactions, orders, or payments) in your own units. |
| 2 | Time window | In which hours, days or periods does `[process]` have to operate, and are there points in the calendar when the timing matters more or less? |
| 3 | Consequence over time | Suppose `[process]` stopped completely. What would you expect to happen after the first few minutes, and what would change as time passed? Please tell me what you would see at each stage. |
| 4 | Peak vs off-peak | How would the consequences differ between a quiet period and peak trading? Please give an example from past experience if you have one. |
| 5 | Manual alternatives | What can people do today if the usual systems are not available? Who does it, how well has it worked, when was it last used or tested, and what limits it? |
| 6 | Safety, legal and contractual | Are there legal, regulatory, safety, contractual or reputational obligations that apply while `[process]` is unavailable? What are they and by when? |
| 7 | Minimum service | If you could only provide part of `[process]`, what is the smallest version that would still be acceptable to the business, and why? |
| 8 | Upstream dependencies | What does `[process]` rely on to work, such as systems, data, suppliers, people or other teams? Which of these might not appear on a formal process map? |
| 9 | Downstream impact | Who or what depends on the output of `[process]`, and what happens to them as time passes if it is unavailable? |
| 10 | Confidence and evidence | How sure are you of your answers to the questions above? Which parts are based on records or experience, and which are your judgment? Who else or what record would confirm them? |

## 4. Prompts the interviewer may use (neutral probes)

Use these only when an answer is vague. They do not suggest an answer.

- "Can you say more about that?"
- "What units would you use to measure that?"
- "When did that last happen, and what was the result?"
- "Who else would know?"
- "What would you need to see to change your answer?"

## 5. Follow-up for blanket claims

Claims such as "everything is critical within one hour" should be explored, not rejected or accepted. Ask the follow-ups below in order, and record the answers separately from the original claim.

| Step | Follow-up question | What it establishes |
|---|---|---|
| 1 | "When you say critical, what does that mean in practice for `[process]`?" | The owner's definition of critical |
| 2 | "What specifically happens at the one-hour point that does not happen at 30 minutes?" | Whether there is a real threshold or an approximate one |
| 3 | "What has been observed before, such as an incident, outage or planned downtime, and what happened?" | Whether the claim rests on experience |
| 4 | "If the process were down for two hours, four hours, or a day, what would be different? What would be the same?" | The time profile of impact |
| 5 | "Which part of `[process]` is critical within the hour, and which parts could wait?" | Whether the claim covers the whole process or only parts |
| 6 | "Does that depend on the time of day or on trading peaks?" | Peak and off-peak differences |
| 7 | "What is the basis for the one-hour figure? A record, a contract, a regulation, or a judgment?" | Source and traceability |
| 8 | "What could we look at together to confirm or change this view?" | Agreement on evidence to test the claim |
| 9 | "If someone else's process were also critical within the hour, what would you want to be done first?" | Relative priority |

If the owner cannot give a basis, record the claim as **an assertion (unverified)** and move to the next question without comment.

## 6. Recording template

Complete one record per interview.

| Field | Entry |
|---|---|
| Interviewee and role | |
| Process | |
| Date and interviewer | |
| Answers to Q1-Q10 (owner's words) | |
| Blanket claims made and follow-up answers | |
| Evidence the owner pointed to (record, incident, date) | |
| Owner's stated confidence | |
| Items to test against evidence | |
| Open points and who can answer them | |

Only the owner's own approved figures, once agreed by the right authority, become business objectives. An interview answer alone is not an approved objective.
