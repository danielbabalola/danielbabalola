# AI Business HQ

**Working prototype · TypeScript, Node.js, Zod and automated tests**

I built a dashboard for reviewing work from ten workspaces for different business roles. The engineering problem that interested me most was what happens between generating a draft and trusting it enough to use it.

## A sales brief with incomplete information

Imagine a company appears in a new research report. Someone on the team might already have spoken to them. If the contact history is out of date, a polished draft could still be the wrong next step.

I built a sales brief workflow that separates research, eligibility checks and human review. The examples below are fictional.

| Evidence available | What a reviewer sees |
| --- | --- |
| The business is a match and the contact history is current. | A candidate with supporting evidence and a draft to review. |
| The business looks promising, but the contact history is missing. | A research item. The draft stays on hold. |
| Two records may describe the same business. | A question about identity before outreach can proceed. |

## What belongs in code?

I use fixed rules for decisions that need to be repeatable. The sample sales brief uses structured inputs and a draft template, so I can test it without a live model or outbound messages. For work that uses a model, the workflow supplies the selected context and role instructions.

**Validate inputs.** Zod checks records before the workflow uses them. I treat missing evidence as an explicit review item. The absence of a record doesn't prove that nobody has made contact.

**Make retries safe.** If two identical requests arrive at once, the reviewer should see one completed result. The test suite covers this case as well as sequential retries.

**Keep reviews attached to the right version.** A review records which run produced the report and a fingerprint of its contents. If the report changes, the old review no longer applies to the revised version.

## What I tested

The automated tests cover all ten workspaces, missing or stale inputs, duplicate runs and changes to a reviewed report. The dashboard lets a reviewer inspect saved results and decide what to do next.

The prototype prepares work for review. It doesn't automatically send the outreach described here. The tests measure whether the workflow handles evidence and approvals correctly.

[Back to Daniel's projects](https://github.com/danielbabalola)
