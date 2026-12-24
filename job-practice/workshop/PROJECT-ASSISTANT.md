# Could you coordinate a small project?

Try a 20-minute work sample. Both role cards describe a fictional situation. Use the facts below, even if your own experience is different.

## Job card

A training centre wants a project assistant to help launch evening courses. The assistant will keep a schedule, alert colleagues when dates move and flag spending above the agreed budget. The advert mentions a shared spreadsheet. It says nothing about who can approve extra spending.

## Experience card

You organise weekend shifts at a café. You keep a rota in a shared spreadsheet. When a supplier moved a delivery to Friday morning, you arranged cover with a colleague and sent the revised rota to the team. The manager handles invoices. You have never approved a purchase.

## 1. Find two matches and one gap

Give yourself five minutes. A match needs an action from the experience card. A job title alone cannot fill a box. For a missing fact, write one question you could ask the employer.

| Duty in the new job | What I have done | What I still need to check |
| --- | --- | --- |
| Keep a schedule | __________________ | __________________ |
| Alert colleagues | __________________ | __________________ |
| Flag extra costs | __________________ | __________________ |

Which question would change your decision to apply? ____________________________________

## 2. Mark three CV lines

Take five minutes. Read each card on its own. Give one point each for a relevant task, a concrete action and a claim you can defend using only the experience card. Reject any unsupported claim regardless of the score.

**Card A**  
“Organised and reliable team player with excellent communication skills.”

**Card B**  
“Rearranged Friday cover after a delivery moved and sent the revised staff rota to the team.”

**Card C**  
“Approved supplier invoices and kept every weekend shift under budget.”

My scores out of three are A ____ B ____ C ____

My own version, using one fact the strongest card left out

______________________________________________________________________________

## 3. Write a team update

Take ten minutes. You are now trying the project assistant's job. Write a message of no more than 70 words for the course coordinator. Explain the issue, choose an option and ask for one decision. Show your arithmetic separately.

- Eight learners need a workbook each on Thursday morning.
- The remaining print budget is £45. The usual printer can deliver eight copies for £32 on Friday.
- A local shop can print all eight by Wednesday afternoon for £5 each. Collection costs nothing. A colleague has confirmed they can collect.
- A courier could deliver the local order on Wednesday for an extra £12. Only the coordinator can approve an overrun.

My calculation __________________________________________________________________

My message _____________________________________________________________________

________________________________________________________________________________

**Optional change at minute five**  
The colleague can no longer collect. Another team member might be free, but has not confirmed. Add one sentence explaining when you would escalate and why.

**Portfolio option** Keep the brief, calculation and revised message together. Label it “Practice project using fictional figures”. Explain which change made you reconsider the plan. Leave out real employer material.

---

## Answer key

**Evidence check** The rota is direct evidence of schedule maintenance. Sending the revision shows how you communicate a change. There is no evidence of checking spend. A useful question would be “Would I compare invoices with a budget sheet, or would someone else send me the exceptions to flag?”

**CV check** A scores 0. It gives no concrete, supported example of a duty. B scores 3. C scores 1 for relevance to spending, but fails the evidence check. An alternative to B is “Updated the shared rota spreadsheet when a delivery moved, arranged Friday cover and circulated the change.”

**Sample work** Eight copies at £5 cost £40. Collection leaves £5. Delivery would cost £52, which exceeds the budget by £7. The £32 option misses the class.

> The usual printer can deliver only on Friday, after Thursday’s class. The local shop can have all eight copies ready on Wednesday for £40, leaving £5. A colleague can collect. Can you confirm today that I should place the local order?

**After the change** A possible revision is “If I can’t confirm a collector by noon today, I’ll ask you to approve the £7 overrun before I book a courier.” Noon is a proposed checkpoint. The brief gives no order cutoff, so check it with the shop.

## Score the update

Give one point per criterion below. For the cost point, include the amount left as well as the price. Rework a missing point and try the message aloud. The score describes this exercise alone.

| Code | One point for | If missing |
| --- | --- | --- |
| time | Explains why Friday misses Thursday’s class | Put the two dates side by side |
| cost | Gives both the £40 cost and £5 remaining | Write quantity, unit cost and subtraction |
| handoff | Requests a specific decision from the coordinator | Replace “thoughts?” with a yes or no question |
| change | Makes collection conditional and seeks approval for the £7 overrun | Mark what was confirmed before the change |

### Rubric for importing into a teaching tool

The same four checks are available below as JSON. Apply the change only if the learner saw it. Leave unattempted checks out of the denominator.

```json
{
  "version": "1.0",
  "scale": [0, 1],
  "criteria": [
    {"id": "time", "pass": "Friday is too late for Thursday", "retry": "#3-write-a-team-update"},
    {"id": "cost", "pass": "GBP 40 total and GBP 5 left", "retry": "#3-write-a-team-update"},
    {"id": "handoff", "pass": "Asks the coordinator for a decision", "retry": "#3-write-a-team-update"},
    {"id": "change", "optional": true, "pass": "Conditions collection on confirmation and escalates GBP 7 for approval", "retry": "#3-write-a-team-update"}
  ]
}
```

[Try the interview questions](QUESTION-CARDS.md) · [Compare a CV with a vacancy in the browser](https://offladder.com/cv#match)

The comparison checks shared words. It can miss equivalent terms. The separate AI rewrite processes text submitted to it.
