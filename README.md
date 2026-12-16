# Sales Follow-Up DE

An open-source project for turning German sales call notes into a follow-up email and a short action list.

The goal is to preserve what the customer and salesperson actually agreed to. If a deadline was only suggested or nobody took ownership of a task, the draft should flag that before the email is sent.

## Example

**Call note (fictional)**  
„Ich schicke Ihnen die Preisübersicht. Freitag wäre für eine Demo denkbar, aber das muss ich intern erst klären.“

**Proposed follow-up email**  
„Vielen Dank für das Gespräch. Wie besprochen, sende ich Ihnen die Preisübersicht. Geben Sie mir gern Bescheid, ob Freitag für eine Demo bei Ihnen passt.“

| Action | Owner | Timing |
| --- | --- | --- |
| Send the pricing overview | Salesperson | No deadline agreed |
| Confirm whether Friday works for a demo | Customer | Friday is tentative |

## Project status

The project is at the design stage. The example above illustrates the intended behavior. The next step is a working prototype that can be tested against fictional German sales calls.
