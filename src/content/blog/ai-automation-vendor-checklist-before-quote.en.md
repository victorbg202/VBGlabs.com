---
title: "AI automation vendor checklist: what to define before requesting a quote"
description: "A practical checklist for comparing AI automation proposals: process, data, permissions, testing, full costs and ongoing ownership."
slug: "ai-automation-vendor-checklist-before-quote"
lang: "en"
translationGroup: "ai-automation-buying-checklist-before-quote"
category: "AI automation checklist"
date: 2026-12-04
relatedSlugs: ["one-page-process-template-before-automation", "ai-or-rules-automation-decision-matrix", "ai-automation-cost-per-case-calculator", "ai-assistant-testing-checklist-before-production"]
---

Before asking for an AI automation quote, a small business should be able to explain the result it needs, the data that enters the process, the decisions AI may propose and the actions that still require a person. You do not need to choose a model or design the architecture. You do need to define the problem, exceptions, permissions, tests and cost measures. This checklist will help you create a comparable brief and identify proposals that are still too vague.

## A useful quote starts before the model discussion

“We want to add AI to sales” is not a scope. It could mean summarising enquiries, qualifying opportunities, retrieving internal information, drafting emails or updating another system. Each option needs different data, permissions and safeguards.

A supplier can help discover the process, but should not invent the business objective. Start with the [one-page process template](/en/blog/one-page-process-template-before-automation/): input, outcome, owner, steps, exceptions and volume. That gives every proposal the same problem to address.

## The 12 questions your brief should answer

### 1. Which observable outcome should improve?

Describe a business outcome, not a technical capability. “Prepare a reviewable record for each incoming enquiry” is more useful than “use an AI agent”. Add a baseline such as time to first review, percentage of incomplete cases, corrections or cost per completed case.

### 2. What starts the workflow, and when is it complete?

Name the input channel —email, form, document, call or record— and the exact output. Define what happens to duplicates, incomplete inputs and connection failures. If nobody can say when a case is complete, the automation cannot be accepted against a clear standard.

### 3. Which normal cases and exceptions exist?

Prepare anonymised examples of normal, ambiguous, incorrect and out-of-scope cases. A demo with three perfect inputs does not represent real work. The quote should cover missing information, competing interpretations and unavailable external services.

### 4. Which work needs AI, and which work needs rules?

AI is useful for interpretation: classifying variable language, summarising, extracting information or preparing a draft. Rules suit exact checks: formats, limits, permissions, calculations and destinations. The [AI-or-rules decision matrix](/en/blog/ai-or-rules-automation-decision-matrix/) helps prevent a model from deciding something that code can verify.

Ask the proposal to separate these layers so you can see which behaviour is probabilistic and which is deterministic.

### 5. Which data may it use, and which data is excluded?

Create a minimal inventory: source, owner, personal or confidential data, retention period and people who need access. Do not hand over an entire database “just in case”. Define the required fields and anonymise samples where possible.

The Spanish data protection authority's guide to [AI assistants and agents](https://www.aepd.es/inforgrafias/infografia-asistentes-agentes-ia.pdf) frames five useful questions: what the agent can see, remember and do, where it sends data, and whether its actions affect other people. Put those questions in the brief and require specific answers.

### 6. What may it read, remember and do for the business?

Do not bundle every permission under “ERP access” or “email access”. Separate reading, creating, changing, sending and deleting. An automation that prepares a draft does not necessarily need permission to send it; one that checks availability should not be able to change prices.

### 7. Which actions require human approval?

Separate informational outputs, proposed actions and actions with external consequences. Sending an email, confirming a booking, changing an amount and rejecting a request do not carry the same risk.

The first version can operate in proposal mode: AI prepares, a person compares the output with its evidence and approves. The approval view should show the action, recipient and exact arguments. A generic “accept” button provides little control.

### 8. How will it show evidence and abstain?

A plausible answer is not enough. If the system extracts a value, it should display the document, passage or record supporting it. If it drafts an answer from a knowledge base, retain the source used.

Define the response to insufficient information: leave the field empty, request a missing item or send the case for review. The [NIST Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) includes confabulation among the risks organisations should measure and manage; confident wording is not evidence.

### 9. Which limits, permissions and stop controls will exist?

Request separate credentials, least-privilege access, volume limits and a clear way to suspend the workflow. External inputs —emails, documents and web pages— should be treated as untrusted data.

The [OWASP prompt-injection guidance](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) recommends validating tool arguments outside the model, enforcing least privilege and requiring approval for consequential actions. A keyword filter or second model is not a substitute for these controls.

### 10. Which tests will determine acceptance?

Keep evaluation examples separate from configuration examples. Include languages, formats, edge cases, incomplete inputs and integration failures. Agree in advance which errors are tolerable and which block deployment.

The [AI assistant testing checklist](/en/blog/ai-assistant-testing-checklist-before-production/) adds cases for sources, abstention, permissions, sensitive data and recovery. Delivery should include the test results, not just a live demonstration.

### 11. What is the full cost per useful case?

Separate implementation, licences, model usage, other APIs, infrastructure, human review and maintenance. Request spending limits and alerts. A low price per million tokens does not reveal the cost of a case that reaches a correct, usable outcome.

Use the [AI automation cost-per-case calculator](/en/blog/ai-automation-cost-per-case-calculator/) with low, expected and high volumes. Include retries, cases routed to review and correction time.

### 12. What is delivered, and who keeps it working?

The quote should list integrations, workflows, configuration, documentation, metrics, tests, training and support. It should explain who controls accounts, credentials and data; what happens when a model or API changes; and how configuration can be exported if the relationship ends.

## A quick proposal scorecard

Give each criterion **0** if it is absent, **1** if it is generic and **2** if it is specific and verifiable.

| Criterion | Control question |
| --- | --- |
| Outcome | Does it define a result and baseline? |
| Scope | Does it delimit inputs, outputs and excluded cases? |
| Data | Does it explain source, use, retention and access? |
| AI and rules | Does it separate interpretation from exact validation? |
| Evidence | Can it show where each value or answer came from? |
| Oversight | Does it identify approvals and an exception owner? |
| Permissions | Does it limit reading, writing, sending and deletion? |
| Testing | Does it include a representative set and acceptance criteria? |
| Cost | Does it include implementation, usage, review and maintenance? |
| Continuity | Does it define monitoring, stopping, export and support? |

A high score does not automatically identify the best supplier, but it exposes gaps. If a proposal cannot specify data, permissions, tests or full costs, it is not yet comparable. If it promises complete autonomy before describing exceptions and approvals, the scope needs another pass.

## A short template to attach to your request for a quote

Copy this structure and complete it for one family of cases:

1. **Current process and problem:** what happens today and who is involved.
2. **Expected outcome:** the concrete output the system should prepare.
3. **Volume and channels:** cases per week or month and input sources.
4. **Examples:** normal, ambiguous, incorrect and out-of-scope cases.
5. **Data:** permitted sources, sensitive data and required retention.
6. **Actions:** what it may propose, execute and send for approval.
7. **Integrations:** current tools and available access methods.
8. **Testing:** metrics, critical errors and acceptance criteria.
9. **Cost:** volume scenarios, limits and included components.
10. **Delivery:** documentation, training, monitoring, support and exit.

This template does not replace any technical, data-protection or legal analysis your case may require. It makes sure that analysis starts from a real process and that each proposal answers the same questions.

If you want to turn this checklist into a realistic scope and budget, VBG Labs can analyse the process, separate AI from deterministic rules and design an [AI automation](/en/automation/) with evidence, human review, cost limits and acceptance criteria. The first step is not giving the model more autonomy. It is deciding which outcome it should help produce, and under which controls.

## Technical references

- [NIST: AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).
- [NIST: Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).
- [AEPD: AI assistants and agents — “Let AI act for you, not without you”](https://www.aepd.es/inforgrafias/infografia-asistentes-agentes-ia.pdf).
- [OWASP: LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html).

