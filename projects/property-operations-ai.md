# Property Operations AI

**Prototype · TypeScript, Zod, JSON Schema and Vitest**

I'm building a way to sort maintenance requests that arrive as short, incomplete messages. My first step was to define which recommendations the software can accept, even when an AI model returns a confident answer.

## What can the software safely infer?

Consider this fictional request.

> The laundry room light is out again. Can someone take a look?

The message reports a failed light. It doesn't establish the cause, name a specific fixture, or give permission to enter. A useful recommendation should preserve those distinctions.

I separated the problem into three parts.

| Stage | Responsibility | Example |
| --- | --- | --- |
| Interpret the message | Separate reported facts from possible explanations. | The light is out. A failed bulb is one possible cause. |
| Check the recommendation | Reject decisions that conflict with the facts or leave a required question unanswered. | If the location is ambiguous and needed for routing, ask for clarification. |
| Leave action to a person | Keep operational decisions separate from the recommendation. | The software cannot authorize entry, dispatch a contractor or approve a repair. |

## Why a valid format isn't enough

A model can return a result that looks complete but contradicts itself. It might flag an emergency and still put the request in the normal queue.

I used **Zod** to validate the data at runtime. The checks look at fields together. An emergency requires immediate human review. If a required detail is missing, the validator rejects a plan to send the request straight to the normal queue. I also generate **JSON Schema** descriptions so other components can use the same field definitions.

## What I can test today

I built a set of **20 evaluation cases** with expected outcomes. Each case describes what the system should recognize and how it should respond.

| Expected urgency | Cases |
| --- | ---: |
| Emergency | 8 |
| Urgent | 5 |
| Routine | 4 |
| Undetermined | 3 |

All eight emergency examples specify immediate human review. The tests check that the examples are internally consistent and that the validator rejects contradictory recommendations.

The prototype stops at recommendations. Measuring how often a model correctly interprets a new request is a separate evaluation.

[Back to Daniel's projects](https://github.com/danielbabalola)
