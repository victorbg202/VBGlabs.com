---
title: "ChatGPT dots come to Plus: what AI agents change for small businesses"
description: "ChatGPT dots are now available with Plus in Europe. What a small business can delegate, where the AI agent is limited and how to run a controlled pilot."
slug: "chatgpt-dots-plus-small-business-ai-agents"
lang: "en"
translationGroup: "chatgpt-dots-plus-small-business-ai-agents-2026"
category: "Applied AI news"
date: 2026-12-09
relatedSlugs: ["ai-agents-small-business-act-across-tools", "business-ai-agents-chatgpt-smes-outside-us", "ai-assistant-testing-checklist-before-production", "measure-ai-automation-quality-cost-metrics"]
---

On 2 December 2026, OpenAI announced that **ChatGPT dots** were available globally with Plus and had reached compatible plans in the European Economic Area. For a freelancer or small business, this is not simply another chat interface. It creates a way to give an AI agent an ongoing responsibility: it can retain project context, work between conversations, use connected apps and return results for review. That can be useful, but it also expands access to data, memory and tools. The sensible starting point is one bounded task with minimum permissions.

## What changed on 2 December

According to [OpenAI's announcement](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/), dots have expanded to ChatGPT Plus worldwide and to compatible Pro, Business Standard and Business Premium plans in regions including the EEA, the UK and Switzerland. Rollout can still be gradual by account and region.

A dot is a proactive assistant inside ChatGPT. Unlike a one-off conversation, it can keep the thread of a project, continue working between messages, run scheduled tasks and alert its user when it finds something relevant. It has its own cloud computer and can use the apps or computers that the user chooses to connect.

The new **Activity** view shows what the dot is doing, what it has completed and whether it needs a decision. That matters: an agent working in the background needs a visible history, not only a final answer.

## It is not a Business Agent or a custom automation

The names sound similar, but the products solve different problems:

| Tool | Primary user | Purpose |
| --- | --- | --- |
| ChatGPT dot | The person or team configuring it | Ongoing help with their own projects and tasks |
| Business Agent in ChatGPT | Potential customers inside ChatGPT | Answers questions about a verified business's offer |
| Custom AI automation | A defined internal process or channel | Connects inputs, models, rules and systems through a designed workflow |

A dot does not automatically publish a customer-facing agent or replace a stable integration with invoicing, CRM or telephony. Our article on [Business Agents outside the US](/en/blog/business-ai-agents-chatgpt-smes-outside-us/) covers the customer channel. The guide to [AI agents acting across business tools](/en/blog/ai-agents-small-business-act-across-tools/) explains the architecture and permissions of a custom process.

## Tasks that can create value for a small business

The best first use case is recurring, reviewable and low consequence. Illustrative examples include:

### Prepare, but do not send, the daily brief

The dot can review a calendar and connected sources to prepare meetings, deadlines or open tasks. A useful output is not a generic summary. It should list the source, proposed action and items that need a decision.

### Maintain project follow-up

It can remember the objective, organise new information, spot a blocker and update a working document for a person to validate. The business should specify which source is authoritative and prevent informal memory from replacing the project's current record.

### Run a recurring check

A scheduled task can review a public source, calendar or folder and notify the user when a condition is met. Define what counts as a change, how often to check and when no notification is needed.

### Prepare content or documentation

The dot can turn approved notes, interviews or documents into consistent drafts and carry style corrections across later work. Publishing, sending or sharing should continue to require confirmation, especially at the start.

“Manage all email”, “run sales” or “make purchases” are poor first scopes. They include many exceptions, other people's data and external actions. Break them into one unit of work that can be observed and corrected.

## Background work and the remaining limits

OpenAI's documentation distinguishes proactive research from actions. Its [dots Privacy Center](https://openai.com/security-and-privacy/dots-privacy/) says that while a dot performs background research, it cannot send email, make changes in apps or control a computer or browser. To act, it needs a task and the relevant access; some steps still require approval.

These safeguards reduce some risks, but they do not make every delegation safe. Custom instructions do not replace technical permissions, and the [getting-started guide](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) warns that a dot can make mistakes. “Never send without asking” is a useful instruction, but it is better not to grant sending capability when a task only needs reading and drafting.

## Data, memory and the Plus–Business difference

A dot can use ChatGPT context, create its own memories and access information from connected apps. Disconnecting an app does not necessarily delete information already obtained from it. Deleting a chat, changing memory and deleting the dot are also different operations.

The workspace type matters for professional use. OpenAI's [data-controls documentation](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt) says model improvement is enabled by default in personal Free, Plus and Pro workspaces, although the user can turn it off. Business, Enterprise and Edu workspace content is not used to train models by default. That distinction does not resolve retention, permissions or data-protection duties on its own, but it should be reviewed before connecting email, calendars or company documents.

The Spanish Data Protection Agency suggests five questions before delegating to an assistant: [what it can see, remember and do; where it sends data; and whether other people are affected](https://www.aepd.es/inforgrafias/infografia-asistentes-agentes-ia.pdf). Email and calendars contain information about customers, suppliers and colleagues, not only the account holder.

## Design the pilot before connecting apps

A short brief can be completed in thirty minutes:

1. **Outcome:** exactly what it should prepare and for whom.
2. **Sources:** which app or folder it needs and what is excluded.
3. **Actions:** what it may read, create, change, send or delete.
4. **Approvals:** what must always wait for confirmation.
5. **Memory:** what it may retain and what it must not remember.
6. **Frequency:** when it works and when it should remain silent.
7. **Stop control:** how to pause the dot and who reviews scheduled tasks.

A first instruction might be: “Every morning, prepare a brief for today's meetings from the calendar. Show time, participants, link and related documents. Do not send messages or change events, and say when a source is unavailable.” It is specific, testable and requires no external action.

Then prepare ten test cases: days without meetings, duplicate invitations, private events, broken links, documents without permission and last-minute changes. The [AI assistant testing checklist](/en/blog/ai-assistant-testing-checklist-before-production/) covers sources, abstention, sensitive data and integration failures.

## Cost and limits: do not assume unlimited capacity

OpenAI says the dot is included with Plus, but also notes that the current daily limit has been temporarily raised and may fall later. Tasks delegated to Work or Codex count against the usage limits for those tools. “Included” therefore does not mean unlimited work or zero process cost.

Measure cases completed, review time and tasks blocked by limits or permissions. The guide to [measuring AI automation](/en/blog/measure-ai-automation-quality-cost-metrics/) offers quality, escalation, time, cost and reliability metrics that also apply to a dot.

## What to do now and what can wait

Now: test one reading-and-preparation responsibility, review Activity daily, limit connected apps and write explicit approval rules. Keep personal and professional workspaces separate and avoid sensitive information until the plan's controls and terms have been reviewed.

Later: consider external actions, local computer access or several simultaneous workflows only after the pilot has tests, an owner and a stop mechanism. If the process needs guaranteed availability, service identities, independent logs or stable integration with business systems, a purpose-built automation is likely to be a better fit.

If you want to decide which responsibility an AI agent can take without unnecessary permissions, VBG Labs' [AI consulting service](/en/consulting/) can turn the process into a pilot with sources, boundaries, tests and metrics. When the use case needs channels and systems connected through business-specific rules, [AI automation](/en/automation/) can build the workflow with human review and traceability.

## Official sources

- [OpenAI: Bringing dots to more people in ChatGPT](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/), 2 December 2026.
- [OpenAI Help Center: Getting started with your dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot), accessed 9 December 2026.
- [OpenAI: dots Privacy Center](https://openai.com/security-and-privacy/dots-privacy/), accessed 9 December 2026.
- [OpenAI Help Center: Data controls in ChatGPT](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt), accessed 9 December 2026.
- [AEPD: AI assistants and agents — let AI act for you, not without you](https://www.aepd.es/inforgrafias/infografia-asistentes-agentes-ia.pdf), 27 October 2026.

