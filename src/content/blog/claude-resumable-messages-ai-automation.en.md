---
title: "Claude launches Resumable Messages: what changes for AI automations"
description: "Learn when Claude’s beta can continue a long response, what your workflow needs to keep, and how to test the cost."
slug: "claude-resumable-messages-ai-automation"
lang: "en"
translationGroup: "claude-resumable-messages-ai-automation"
category: "Applied AI news"
date: 2026-12-30
relatedSlugs: ["measure-ai-automation-quality-cost-metrics", "ai-agent-permissions-matrix-read-propose-act"]
---

Anthropic released **Resumable Messages** in beta for the Claude API on **22 December 2026**. If a long response reaches a supported pause and the API returns a token, your integration can carry on with the same assistant turn. For a small team that regularly restarts half-written reports, the launch gives it another recovery option to test. [Anthropic’s release notes for 22 December](https://platform.claude.com/docs/en/release-notes/overview#december-22-2026).

## What can continue after a pause?

One assistant turn can now span multiple API requests. According to the [Resumable Messages documentation](https://platform.claude.com/docs/en/build-with-claude/resumption), Claude can pause when it reaches the output limit or server timeout, or when the turn pauses for another supported reason. The integration returns the token with the completed content blocks. Claude replays an unfinished block from its beginning. If you show text as it arrives, account for the replay so readers see one copy.

This is a Messages API beta. Check Anthropic’s availability table for your model and hosting platform as well as the request options you rely on. Some responses have no token. Your integration also needs a way to recover if communication fails before it receives one. The latest token expires after **24 hours**, so longer delays need a recovery path based on your own saved work. [Anthropic’s limits and best practices](https://platform.claude.com/docs/en/build-with-claude/resumption#best-practices).

## What a reporting workflow could do with it

Suppose a maintenance business prepares a monthly report from approved job records. Its software calculates the totals. Claude writes a narrative covering repeat faults, open work and questions for the next meeting, with references to the records. A colleague checks the draft for completeness and verifies the figures before sharing it.

If the model stops halfway through a section and returns a valid token, the workflow can save the completed blocks and resume the turn. If that token never arrives or expires, the team can generate the remaining section from saved inputs, instructions and progress. Previously approved sections are still there to use. This is an illustrative workflow.

If your reports already consist of short, independent sections that you can regenerate cheaply, that recovery mechanism may be enough. A trial is more relevant where the writing needs continuity across one long turn and a full restart creates meaningful delays or rework.

## Keep a separate record of completed actions

A resumption token helps you continue a turn. Your application still needs a record of any actions that change business data. If the workflow created a follow-up task before the report stopped, check the existing action record or destination before creating another. An identifier tied to the task in your own workflow helps you recognise the same operation.

For a pilot, begin with drafts and a named reviewer. Keep the source files, approved sections and confirmed action outcomes separately. Restrict access to temporary data needed by the integration. Set a limit on how long a turn may run, and leave a pending item with an owner if the limit is reached. The [AI agent permissions matrix](/en/blog/ai-agent-permissions-matrix-read-propose-act/) can help define when an agent may read a record, suggest a change or execute one.

## Compare cost per report that passes review

Run both versions with the same documents. Include a routine report, a report that tends to stop early and a case where a token is missing. Compare the number of complete reports, time spent on review and total cost per accepted report. Anthropic counts prior output as input when a request resumes, so include those continuation requests in the cost. [Anthropic’s pricing considerations](https://platform.claude.com/docs/en/build-with-claude/resumption#considerations).

Set a maximum number of resumptions and test the handoff when the limit is reached. A recurring report that often needs a full restart is a better test than a short summary that already finishes reliably. Use the [guide to measuring AI automation](/en/blog/measure-ai-automation-quality-cost-metrics/) to record differences in quality, review time and overall cost.

If interrupted AI reports are creating rework in your business, we can assess where progress is lost and compare resumption with shorter stages and saved checkpoints. [VBG Labs AI automation services](/en/automation/).

## Sources

- [Anthropic: Claude Platform release notes, 22 December 2026](https://platform.claude.com/docs/en/release-notes/overview#december-22-2026)
- [Anthropic: Resumable Messages, availability, limits and cost](https://platform.claude.com/docs/en/build-with-claude/resumption)
