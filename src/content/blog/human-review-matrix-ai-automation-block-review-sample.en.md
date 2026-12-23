---
title: "Human-review matrix for AI automation: block, review or sample"
description: "A practical tool for deciding which AI automation outputs need approval, exception review, sampling or automatic execution."
slug: "human-review-matrix-ai-automation-block-review-sample"
lang: "en"
translationGroup: "ai-automation-human-review-matrix"
category: "AI automation tool"
date: 2026-12-18
relatedSlugs: ["ai-agent-permissions-matrix-read-propose-act", "measure-ai-automation-quality-cost-metrics", "ai-assistant-testing-checklist-before-production", "automate-meeting-minutes-ai-transcript-reviewable-actions", "gemini-agent-google-workspace-business-small-business-review-enable"]
---

Human review in an AI automation does not have to be all or nothing. Assign each output or action to one of four modes: **block until approved**, **review only on exception**, **sample periodically**, or **execute automatically**. The right mode depends on the harm an error could cause, whether the action is reversible, what evidence is available and how easily problems can be detected. This matrix helps a small business make that decision case by case, with a named owner and a stop condition.

## Reviewing everything can also be poor design

Putting a person in front of every output sounds cautious, but it can create queues, mechanical reviews and overconfidence in the system. If the reviewer only clicks “approve” without seeing the source or understanding the risk, the control is largely cosmetic. At the other extreme, automating the whole workflow because average accuracy is high can turn a rare error into an external action that is hard to repair.

The [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) calls for risk management tailored to context. Its [Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) recommends defining human oversight roles, comparing outputs with the organisation's risk tolerance and establishing ongoing monitoring and periodic review. It does not prescribe one percentage of cases for everyone to review; the arrangement has to fit the use case.

## The four review modes

| Mode | When it fits | Minimum control |
| --- | --- | --- |
| **Block and approve** | The action has an external effect, is hard to undo, or could affect rights, money, sensitive data or commitments | The reviewer sees the input, sources, proposal and exact action before authorising it |
| **Exception review** | Normal cases follow clear rules, but some arrive incomplete, contradictory or out of scope | Deterministic checks route the exception to a queue with a reason and owner |
| **Sampling** | The output is low impact and reversible, but drift or systematic errors still need to be found | Stratified sample, stable criteria, correction log and stop threshold |
| **Automatic execution** | Impact is low, the action can be undone and validation prevents unintended consequences | Limits, logs, alerts, recovery and residual sampling |

Automatic does not mean invisible. A process can execute without case-by-case approval while preserving evidence, alerting on anomalies and allowing a change to be stopped or reversed.

## Score the action, not the model

Do not choose the review level from a label such as “advanced model” or from a generic confidence score. Create one row for every output or action and assess these seven dimensions:

1. **Impact if wrong.** Would it only require an internal correction, or could it affect a customer, payment, deadline or decision?
2. **Reversibility.** Can it be undone fully and quickly? Will a message or effect remain after reversal?
3. **Evidence.** Can a reviewer check the proposal against a passage, document or reliable data point?
4. **Detection.** Can an independent rule find missing fields, conflicts, out-of-range amounts or unauthorised recipients?
5. **Sensitivity.** Does it involve personal, confidential, contractual or specially protected data?
6. **Scale.** Would one record be affected, or could the error be repeated across hundreds of cases?
7. **Change.** Do inputs, sources, models or rules change frequently?

The [AI-agent permissions matrix](/en/blog/ai-agent-permissions-matrix-read-propose-act/) answers what a system may read, propose or execute. This matrix answers **who should inspect each result and when**. The two controls work together.

## A starting decision matrix

Use this table as a starting point, not an automatic policy:

| Observed condition | Suggested initial mode |
| --- | --- |
| External, legal or financial consequence, or hard to reverse | Block and approve |
| Source is missing, inputs conflict or a rule fails | Exception review |
| Internal, reversible output with a stable track record | Sampling |
| Low-impact action, checked by rules and easy to undo | Automatic execution with monitoring |
| Model, prompt, source or integration changes | Temporarily increase review |
| Critical error or new failure pattern appears | Stop, investigate and revalidate |

One critical condition can override all the others. Do not offset an irreversible action with the fact that the model extracts many other fields correctly.

## Example: qualifying inbound enquiries with AI

Imagine an automation that reads an inbound enquiry, extracts details, proposes a priority and prepares the next step. The same review mode need not apply to the entire workflow:

| Output or action | Initial mode | Why |
| --- | --- | --- |
| Detect language and channel | Automatic with sampling | Low impact and easy to correct |
| Extract name, company and need | Sampling; exception if no source is present | The value can be checked against the original message |
| Propose urgency | Exception review | Ambiguous wording or conflicting dates require judgement |
| Create an internal label | Automatic | Reversible and not communicated to the customer |
| Draft a reply | Internal sampling; approval before sending | Plausible text can contain an unauthorised commitment |
| Confirm a price, deadline or acceptance | Block and approve | It creates an external expectation and may have commercial impact |
| Discard the enquiry | Block during the pilot | A false negative could lose an opportunity without an obvious signal |

This is a design example, not a client result. The modes should be adjusted using real cases, agreed criteria and pre-production tests.

## Designing useful exception review

“Low confidence” is not a sufficient definition. A model percentage may not be calibrated for your workflow. Combine observable signals:

- a required field is absent or the source does not contain the value;
- two sources provide incompatible information;
- an amount, date or recipient is outside its permitted range;
- the case matches no allowed category;
- the model still returns the wrong format after a retry;
- sensitive data or instructions outside the workflow's remit appear;
- an external check cannot confirm the identifier or status.

The queue should show the case, routing reason, sources and available action. A generic “review” label simply transfers the full investigation to the person.

## Sampling without misleading yourself

A purely random sample may miss the rare cases that matter most. Stratify it by input type, language, channel, supplier, amount band or any other variable that changes risk. Always include new cases, resolved exceptions and outputs produced after a version change.

Record approvals, minor edits, substantial corrections, critical errors and review time. The guide to [measuring an AI automation](/en/blog/measure-ai-automation-quality-cost-metrics/) explains how to separate quality, abstention, evidence, cost and reliability. The [NIST Measure Playbook](https://airc.nist.gov/airmf-resources/playbook/measure/) also suggests documenting the degree of human oversight, overrides, reported errors and accountable go/no-go decisions.

There is no universal sampling percentage. Start conservatively, set a minimum sample for each relevant group and adjust it using evidence. If review is reduced, move one level at a time and continue to track critical errors separately.

## A worksheet you can fill in today

Create a table with one row for each output or action and these fields:

| Field | What to document |
| --- | --- |
| Output or action | Exactly what the AI produces or executes |
| Possible harm | What happens if it is wrong, late or incomplete |
| Reversibility | How it is undone and how long that remains possible |
| Visible evidence | What source the reviewer can verify |
| Validation | What rules run outside the model |
| Exceptions | What signals route the case |
| Review mode | Block, exception, sampling or automatic |
| Owner | Who reviews, decides and stops the flow |
| Measurement | Errors, corrections, time and volume by segment |
| Stop threshold | What incident pauses the flow or increases review |

Then run the normal, incomplete, ambiguous and adversarial cases in the [AI-assistant testing checklist](/en/blog/ai-assistant-testing-checklist-before-production/). For workflows that turn transcripts into tasks, the guide to [AI meeting minutes](/en/blog/automate-meeting-minutes-ai-transcript-reviewable-actions/) shows why keeping the supporting quote, owner and approval before execution matters.

## Five common mistakes

- **Approving entire batches.** A green header does not explain what will happen in each case.
- **Reviewing only easy cases.** Samples need rare segments and recent changes.
- **Using model confidence alone.** Compare it with observed errors and external rules.
- **Keeping permanent manual review without a learning loop.** Corrections should update tests, instructions or limits.
- **Reducing controls because volume grows.** Volume increases the reach of an error; it does not show that risk has fallen.

The matrix does not remove human judgement. It places it where it can prevent consequences, learn from errors and avoid becoming a bottleneck. If you want to apply it to a specific process, VBG Labs' [AI consulting service](/en/consulting/) can help define risks, owners, test cases and thresholds. Once the design has been validated, an [AI automation](/en/automation/) can implement exception queues, visible evidence, logs, sampling and stop mechanisms.

## Sources

- [NIST: Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://www.nist.gov/itl/ai-risk-management-framework)
- [NIST: Artificial Intelligence Risk Management Framework — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)
- [NIST AI RMF Playbook: Measure](https://airc.nist.gov/airmf-resources/playbook/measure/)
