---
title: "AI transparency: what small businesses should review after 2 December"
description: "Article 50 of the EU AI Act now applies in full. A practical guide to distinguishing disclosure, detectable marking, bots and editorial review."
slug: "ai-transparency-small-business-article-50-december"
lang: "en"
translationGroup: "ai-transparency-article-50-small-business-2026"
category: "Applied AI news"
date: 2026-12-16
relatedSlugs: ["ai-literacy-businesses-what-to-document", "ai-voice-bots-small-business-pilot", "ai-agent-permissions-matrix-read-propose-act", "ai-assistant-testing-checklist-before-production"]
---

The limited transition period for detectable marking by certain older generative AI systems ended on 2 December 2026. That does not mean every AI-assisted image, paragraph or email now needs the same visible label. Article 50 of the EU AI Act distinguishes between the **system provider**, the business that **deploys or uses it professionally**, the type of content and how people encounter it. A small business should classify its real use cases and test each one, rather than placing a generic AI notice on everything.

## What changed on 2 December

Article 50's transparency duties have applied since 2 August 2026. The European Commission provided one narrow transition: providers of systems placed on the market before that date had until **2 December 2026** to meet the requirement for synthetic output to be marked in a machine-readable format and detectable as AI-generated or manipulated.

The Commission's [official Article 50 questions and answers](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act) confirm that this grace period concerned only Article 50(2). It did not postpone other duties concerning bots, emotion-recognition or biometric-categorisation systems, deepfakes or certain public-interest text. Content generated before 2 August does not have to be labelled retrospectively, although the Commission encourages relevant deployers to do so where possible.

The date mainly affects providers of older generative systems, but it is also a useful checkpoint for customers. If a vendor says its output includes marks or metadata, the business should know which formats are covered and whether exporting, editing or publishing the file preserves them.

## First identify whether you are a provider or deployer

A business can play different roles in different projects. The Commission's [Article 50 guidelines](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems) draw the distinction:

| Role | Small-business example | What to review |
| --- | --- | --- |
| Provider | Develops an assistant and markets it under its own name | System design, interaction notice and detectable marking where applicable |
| Deployer | Uses a third-party platform to serve customers or create content | Transparency in the specific use, particularly for deepfakes, certain public text and biometric or emotion systems |
| Internal user | An employee obtains a draft and reviews it | Internal policy, data, review and editorial accountability; this is not automatically the same as uncontrolled publication |

Building an integration, rebranding a system or offering it to third parties may change the company's role. The label in a contract is not enough to decide. Where the classification is uncertain, specialist advice is appropriate.

## Four situations a small business should keep separate

### 1. An AI bot or agent talks directly to a person

The [consolidated Article 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50) requires systems intended to interact directly with people to be designed so those people know they are interacting with AI, unless that fact is obvious in context. The information must be clear and accessible, no later than the first interaction.

For a website bot or [AI voice bot](/en/blog/ai-voice-bots-small-business-pilot/), test the actual customer journey: start a conversation and listen to or read the opening message. Do not rely solely on a setting in an admin panel. If the bot hands the conversation to a person, make that change understandable as well.

### 2. The system generates text, images, audio or video

Article 50(2) requires the provider to incorporate machine-readable, detectable marking. The guidelines recognise technical proportionality and certain exclusions, including standard assistive editing, some machine-to-machine communication and closed industrial settings.

Technical marking is not the same as adding a visible sentence beneath every post. A business buying the tool should ask which outputs are marked, how the technique works, what its limitations are and what happens after cropping, conversion or publication through another platform. Keep the vendor's answer and test the real workflow.

### 3. The business publishes a deepfake or synthetic recreation of a real person

When a deployer uses AI to generate or manipulate image, audio or video that constitutes a deepfake, it must disclose that the content was artificially generated or manipulated. Artistic, creative, satirical or fictional works may use an appropriately adapted disclosure that does not hamper the work, but the manipulation still requires transparency.

A fictional avatar should not automatically be treated as equivalent to cloning a real person's face or voice. For a campaign, record the source material, permissions and planned disclosure before publication, not after the content is circulating.

### 4. AI drafts text about matters of public interest

The deployer's visible-disclosure duty does not cover every piece of marketing copy. Article 50(4) addresses AI-generated or manipulated text published to inform the public about matters of public interest. It provides an exception when the content has undergone **human review or editorial control** and a natural or legal person holds editorial responsibility for publication.

That makes review a genuine function, not a checkbox. Someone needs to verify facts and sources, correct the content and approve the final version. A reviewed draft should not be treated as equivalent to text published automatically with no accountable editor.

## An operational checklist for this week

1. **Inventory external AI uses.** Include chat, voice, avatars and published images, video, audio and text.
2. **Assign the company's role in each use.** Provider, deployer and internal user do not carry the same duties.
3. **Classify the output.** Direct interaction, synthetic content, deepfake, public-interest text, biometrics or emotion recognition.
4. **Test the first experience.** Use the bot, agent or call as a customer would and capture the notice they receive.
5. **Request vendor evidence.** Ask for marking documentation, supported formats, limitations and changes made after 2 December.
6. **Define editorial review.** Record who checks sources, who may publish and where approval is logged.
7. **Keep one record per system.** Note purpose, data, owner, provider, notices, tests, incidents and review date.

The guide to [documenting business AI use](/en/blog/ai-literacy-businesses-what-to-document/) provides a structure for the inventory. If the system also reads data or takes actions, add an [AI agent permissions matrix](/en/blog/ai-agent-permissions-matrix-read-propose-act/) and production tests.

## What not to do

Do not add “made with AI” to everything without understanding the scenario. That can obscure the cases where a specific, visible disclosure matters. Do not assume a superficial review removes every duty. And do not assume the platform solves the entire problem: a provider may supply technical marking while the customer remains responsible for how it deploys and publishes the output.

Useful transparency enables a person to understand what they are interacting with or what has been manipulated. An internal policy, a machine-readable mark and a visible notice serve different purposes.

## A proportionate starting point

A small business can begin with the three systems that have the greatest external exposure. Record the company's role, simulate the customer experience, inspect the outputs and correct first the cases that could mislead someone or publish content without control.

This article summarises general information and is not legal advice. If you want to turn transparency duties into understandable technical requirements, tests and controls, VBG Labs' [AI consulting](/en/consulting/) can help define the use cases. Once the design is clear, an [AI automation](/en/automation/) can incorporate notices, human review, audit records and controlled publishing.

## Sources

- [European Commission: consolidated Article 50 of the EU AI Act](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50)
- [European Commission: guidelines on transparency obligations, 20 July 2026](https://digital-strategy.ec.europa.eu/en/library/guidelines-transparency-obligations-providers-and-deployers-ai-systems)
- [European Commission: questions and answers on Article 50](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act)
- [Spanish AI supervisory agency: transparency guidelines and FAQ](https://aesia.digital.gob.es/es/recursos/ria-articulo-50-faqs-directrices-sobre-transparencia)
