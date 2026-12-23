---
title: "AI agent permissions matrix: what agents may read, propose or execute"
description: "A practical tool for defining an AI agent's autonomy through data scope, actions, risk, human approval, audit trails and recovery."
slug: "ai-agent-permissions-matrix-read-propose-act"
lang: "en"
translationGroup: "ai-agent-permissions-matrix-read-propose-act"
category: "AI agent tool"
date: 2026-12-11
relatedSlugs: ["ai-agents-small-business-act-across-tools", "ai-assistant-testing-checklist-before-production", "automating-shared-inbox-ai-worked-example", "ai-literacy-businesses-what-to-document", "human-review-matrix-ai-automation-block-review-sample", "gemini-agent-google-workspace-business-small-business-review-enable"]
---

An AI agent should not receive one broad permission to “access the tools”. A business needs to separate what it may retrieve, prepare, change and execute in front of customers or suppliers. This matrix defines autonomy action by action, combining data scope, impact, human approval, logging and recovery. A small business can use it to design a pilot, assess a proposal or constrain an agent that is already being tested.

## Why an ordinary user role is not enough

Connecting an agent to email, a calendar or a management system does not explain what it may do there. “Email access” could mean reading one inbox, searching every message, creating a draft, sending it or deleting it. The risk changes sharply at each step.

It is also important to separate model capability from real permission. The agent may be able to draft a reply, but that does not mean it should be allowed to send it. It may identify a date in a document without being authorised to change the calendar. The guide to [AI agents acting across business tools](/en/blog/ai-agents-small-business-act-across-tools/) explains the broader architecture; this matrix turns it into specific decisions.

## Five levels of autonomy

Assign one of these levels to every action in the process. The same agent might have level 2 access to email and level 0 access to invoicing.

| Level | What the agent does | Example | Minimum control |
| --- | --- | --- | --- |
| **0. No access** | Receives no data and cannot call the tool | Cannot see payroll or credentials | Technical separation and denial test |
| **1. Retrieve** | Reads authorised sources without changing them | Finds an internal policy | Source filter, identity and access log |
| **2. Propose** | Prepares an output but does not apply it | Drafts an email or suggests a meeting | Visible evidence and human review |
| **3. Reversible action** | Makes bounded changes that can be undone | Adds a label or creates a task | Limits, log, notification and undo |
| **4. External-impact action** | Sends, confirms, publishes or changes sensitive data | Sends a quote or confirms a booking | Explicit approval, checks outside the model and recovery |

Level 4 does not mean “full autonomy”. It means the action has external consequences or is hard to reverse. In many processes, the right design will be to keep it under human approval permanently.

## The permissions matrix to complete

Create one row per action, not one row per application. “Gmail” is too broad. “Read support emails received in the past 30 days” can be verified.

| Field | Question to answer |
| --- | --- |
| **Exact action** | What does it retrieve, create, change, send or delete? |
| **Data and scope** | Which folders, fields, dates, customers or documents may it use? |
| **Level** | Is it retrieval, proposal, reversible action or external action? |
| **Conditions** | When is it allowed, and which cases are excluded? |
| **Approval** | Who reviews what, with which information visible? |
| **Validation** | Which exact checks happen outside the model? |
| **Limits** | How many actions, what value, which recipients or what hours? |
| **Audit trail** | Which input, source, decision, user and result are retained? |
| **Recovery** | How is the case stopped, undone or escalated? |

Do not combine distinct operations in one row. Reading a contact and updating it require different permissions, tests and recovery paths.

## Score the risk before granting autonomy

Score each action from 0 to 2 across five dimensions:

- **data sensitivity:** public, internal or personal/confidential;
- **scope:** one case, a limited set or broad access;
- **external impact:** none, internal communication or an effect on customers and suppliers;
- **reversibility:** easy, partial or difficult to undo;
- **detectability:** the error is seen before the action, shortly afterwards or may remain hidden.

This does not need to become a universal formula. The score helps compare actions within the same process and exposes missing controls. A useful starting rule is:

- **0–2 points:** test in retrieval mode, with logging;
- **3–5 points:** use proposal mode or reversible changes;
- **6–8 points:** require human approval and strict limits;
- **9–10 points:** redesign the action, reduce its scope or keep it outside the agent.

An operation involving particularly sensitive data or legal consequences may require stronger control even with a low score. The matrix supports a structured discussion; it is not a substitute for legal or data-protection advice.

## Worked example: an AI agent for a shared inbox

Imagine an agent helping with incoming sales enquiries. It does not need the same level across the whole workflow.

| Action | Initial level | Approval and limits |
| --- | --- | --- |
| Read messages sent to `enquiries@` | 1 | New messages only; personal folders excluded |
| Classify subject and urgency | 2 | Shows the text supporting its proposal |
| Extract name, company and requirement | 2 | Editable fields with the source visible |
| Create a CRM task | 3 | Cannot change stage or value; checks duplicates |
| Prepare a reply | 2 | Draft shows data used and warnings |
| Send the reply | 4 | Human approval and confirmed recipient |
| Delete or archive the message | 0 in the pilot | Out of scope until the process is validated |

This design already creates value: it organises incoming work and prepares the next step without turning a classification error into a sent email. The [shared-inbox worked example](/en/blog/automating-shared-inbox-ai-worked-example/) explains how to combine AI, rules and review without enabling automatic sending.

## Four controls the same model should not own

### 1. Identity and data scope

The system should filter sources for the user and case before context reaches the model. Do not rely on a text instruction to prevent access to a folder or customer.

### 2. Tool arguments

Validate recipients, identifiers, amounts, formats and limits with deterministic code or rules. The agent may propose the values; a separate layer should decide whether they are admissible.

### 3. Approval of the exact action

The reviewer needs to see what will happen: recipient, content, affected record and data used. A generic “approve” button without those details creates an illusion of control.

### 4. Logging and shutdown

Retain the input, sources, proposal, validations and result. Decide who can suspend credentials or stop the queue. The [NIST Generative AI Risk Management Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) recommends documenting use, monitoring systems and establishing incident-response processes. Spain's data-protection authority offers five useful questions in its [guidance for assistants and agents](https://www.aepd.es/infografias/infografia-asistentes-agentes-ia.pdf): what they may see, remember and do, where data is sent, and whether third parties are affected.

## Turn the matrix into a pilot

1. Choose one family of cases and define the useful result.
2. List every read and write operation, including errors, retries and escalations.
3. Assign a level, risk, limit and owner to every row.
4. Start one level below the autonomy you eventually want.
5. Prepare normal, ambiguous, incomplete and malicious cases.
6. Measure corrections, escalations, errors and review time.
7. Expand a permission only when tests support that specific change.

The [AI assistant testing checklist](/en/blog/ai-assistant-testing-checklist-before-production/) helps validate sources, permissions, refusal and recovery. Use the [AI literacy documentation guide](/en/blog/ai-literacy-businesses-what-to-document/) to record owners, tools and internal rules as well.

If you want to turn this matrix into a pilot with defined scope, permissions and test criteria, VBG Labs [AI consulting](/en/consulting/) can help structure it. Once the actions are bounded, an [AI automation](/en/automations/) can implement least-privilege credentials, deterministic validation, human approval, audit trails and shutdown mechanisms by design.

