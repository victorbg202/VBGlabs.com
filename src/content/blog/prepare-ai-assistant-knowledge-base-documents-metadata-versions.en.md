---
title: "How to prepare a knowledge base for an AI assistant: documents, metadata and versions"
description: "A practical guide to organising documents, chunks, metadata, permissions and versions before connecting them to a RAG AI assistant."
slug: "prepare-ai-assistant-knowledge-base-documents-metadata-versions"
lang: "en"
translationGroup: "prepare-ai-assistant-knowledge-base-documents-metadata-versions"
category: "Practical AI guide"
date: 2026-12-21
relatedSlugs: ["rag-small-business-ai-assistant-documents", "rag-long-context-fine-tuning-ai-assistants", "ai-assistant-testing-checklist-before-production", "measure-ai-automation-quality-cost-metrics"]
---

To prepare a knowledge base for an AI assistant, do not begin by uploading the entire shared drive. Define the questions it should answer, select current and authoritative sources, assign an owner to every document, and preserve metadata for versions, permissions and provenance. Then split the content into meaningful chunks, index only what each user is allowed to access, and test retrieval before assessing the AI's final wording.

## A knowledge base is not a copy of every folder

A RAG assistant searches for passages related to a question and gives them to a model as context for its answer. If the index contains drafts, duplicates and conflicting documents, the search can retrieve any of them with the appearance of authority.

Start with a specific outcome: answering internal returns questions, finding installation instructions or checking approved catalogue terms. The guide to [RAG for small businesses](/en/blog/rag-small-business-ai-assistant-documents/) helps determine whether retrieval is the right approach. This article tackles the document preparation that follows.

Set the scope using real questions:

- who will use the assistant and for what task;
- which sources may support an answer;
- which questions should be handed to a person;
- what information must never enter the index;
- which source wins when two versions conflict.

A small, coherent collection is a better pilot than thousands of files added “just in case”.

## 1. Build an inventory before indexing

Create one row per document or source. A spreadsheet is enough to begin; a complex platform is not required.

| Field | Practical question |
| --- | --- |
| Identifier | How will this source remain distinct if its filename changes? |
| Title and type | Is it a manual, procedure, price list, FAQ or policy? |
| Owner | Who confirms the content and approves changes? |
| Status | Is it a draft, current, superseded or archived? |
| Version and validity | When did it take effect and which version does it replace? |
| Audience | Which teams or roles may access it? |
| Sensitivity | Does it contain personal, contractual or confidential information? |
| Origin | Where is the original document that a person can open? |
| Update trigger | What event requires it to be reviewed? |

Do not ask the AI to infer these fields from the text when they act as business controls. Ownership, validity and permissions should come from a reliable, editable source.

The [NIST Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) recommends documenting reliance on upstream data sources and content provenance. For a RAG knowledge base, this means tracing every chunk back to its original document, version and location.

## 2. Clean content without flattening its structure

Before splitting documents, remove noise such as repeated headers, page footers, navigation menus, textual watermarks and blank pages. Check the extracted text from scanned PDFs as well.

Cleaning does not mean turning everything into one flat block. Preserve:

- headings, subheadings and section hierarchy;
- tables together with their headers and units;
- numbered lists when order matters;
- warnings, exceptions and notes alongside the relevant step;
- a page, section or anchor that opens the source.

A table row separated from its headers, or an exception detached from its rule, can change the meaning. For important charts, diagrams and screenshots, decide whether a validated description is needed or whether users should be taken straight to the original document.

## 3. Split by idea, not size alone

Chunking turns each document into retrievable units. [Microsoft's guidance on chunking documents for RAG](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents) explains that chunks avoid truncation and may improve search precision when one document covers several topics. Its architecture guidance recommends keeping each chunk focused, ideally, on one coherent idea or concept.

There is no universal chunk size. Start with these rules:

1. Prefer boundaries at headings, sections or complete paragraphs.
2. Keep a rule together with its conditions and exceptions.
3. Do not detach a table row from the columns that give it meaning.
4. Repeat a small amount of context only when an idea crosses a boundary.
5. Add the document title and parent section to each chunk.
6. Compare several sizes using the pilot's real questions.

Chunks that are too small can lose context. Oversized chunks may combine unrelated topics and retrieve excess text. The right choice is the one that finds the passage supporting the answer, not the one that creates the most vectors.

## 4. Use metadata to filter before searching

Metadata is more than a label for citations. It can narrow the search space according to the user and use case. The official [Azure AI Search filter documentation](https://learn.microsoft.com/en-us/azure/search/search-filters) describes using nonvector fields for selection criteria, including security filters. Google Cloud also documents [metadata-based filtering during retrieval](https://docs.cloud.google.com/gemini/platform/build/rag-engine/use-metadata-search).

For a small business, a minimum schema might include:

| Metadata | Example use |
| --- | --- |
| `source_id` | Return to the original document |
| `title` and `section` | Show an understandable citation |
| `version` and `valid_from` | Exclude superseded versions |
| `status` | Retrieve current content only |
| `department` | Restrict search to the relevant function |
| `allowed_roles` | Apply permissions before retrieval |
| `language` | Prefer the appropriate edition |
| `sensitivity` | Exclude material outside the approved use case |

Exact field names depend on the platform. The principle does not: filter the collection before giving context to the model. A prompt saying “do not reveal management documents” is not a substitute for technical access control.

## 5. Treat versioning as a workflow, not a field

Recording `version 3` does not explain what happens when version 4 arrives. Define the entire lifecycle:

1. The owner approves the new source.
2. The system processes it in a staging area.
3. Text, chunks, metadata and permissions are checked.
4. Regression questions run against the new version.
5. The updated index or chunk set is published.
6. The previous version is excluded from search but remains traceable.
7. Date, owner and reindexing outcome are recorded.

Avoid silently overwriting the previous document. If an answer changes, you need to know which source was active. The [AI-assistant testing checklist](/en/blog/ai-assistant-testing-checklist-before-production/) includes tests for conflicting versions, permissions and verifiable citations.

## 6. Separate three kinds of test

When an answer fails, identify the layer responsible:

- **Ingestion:** text, a table or metadata was extracted incorrectly.
- **Retrieval:** search missed the right passage or included an obsolete version.
- **Generation:** the passage was correct, but the answer misread or misquoted it.

For every test question, store the expected source, the supporting passage and whether the assistant should answer or abstain. First measure whether the right passage appears among the retrieved results. Only then evaluate the wording. The guide to [measuring an AI automation](/en/blog/measure-ai-automation-quality-cost-metrics/) helps separate grounding, critical errors, human review and cost.

## Example: customer service procedures

Imagine a company with a general returns policy, product-family exceptions and internal instructions. Its pilot should not index years of old email and every folder belonging to the department.

It could begin with ten approved documents. Each chunk retains product, market, effective date, permitted role and a link to the original. General terms and exceptions remain in separate chunks but are connected through metadata. If a question does not identify the product or retrieves two incompatible rules, the assistant does not decide: it asks for the missing detail or routes the case to a person.

This is an illustrative design, not a client result. The pilot's value lies in checking whether the knowledge base retrieves the right rule and exposes gaps in the documentation.

## Checklist before connecting a model

- [ ] The use case and target questions are bounded.
- [ ] Every source has an identifier, owner, status and validity period.
- [ ] Drafts, duplicates and superseded versions are excluded.
- [ ] Conversion preserves sections, tables and links to the original.
- [ ] Chunks keep ideas, conditions and exceptions coherent.
- [ ] Metadata can filter by role, status, language and sensitivity.
- [ ] Permissions are applied before retrieval.
- [ ] There is a publishing, reindexing and withdrawal process.
- [ ] Tests distinguish ingestion, retrieval and generation.
- [ ] A named person reviews incidents and expired content.

A useful knowledge base is not the one with the most documents. It is the one that retrieves an authorised, current and verifiable source for the right question. If you want to organise the use case, sources, permissions and tests before investing in a platform, VBG Labs' [AI consulting service](/en/consulting/) can define a bounded pilot. Once the knowledge base is governed, an [AI automation](/en/automation/) can synchronise sources, reindex changes, apply filters and log answers.

## Sources

- [NIST: Artificial Intelligence Risk Management Framework — Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence)
- [Microsoft Learn: Chunk large documents for RAG and vector search](https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents)
- [Microsoft Learn: Filters in Azure AI Search](https://learn.microsoft.com/en-us/azure/search/search-filters)
- [Google Cloud: Filter with metadata search](https://docs.cloud.google.com/gemini/platform/build/rag-engine/use-metadata-search)
