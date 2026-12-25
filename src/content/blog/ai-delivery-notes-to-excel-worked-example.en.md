---
title: "AI delivery note extraction to Excel: a worked example with line-item checks"
description: "Turn delivery notes into Excel rows with AI while checking quantities and units, keeping source evidence and preventing duplicate exports."
slug: "ai-delivery-notes-to-excel-worked-example"
lang: "en"
translationGroup: "ai-delivery-notes-to-excel"
category: "AI automation worked example"
date: 2026-12-25
relatedSlugs: ["ai-document-data-extraction-small-business-guide", "human-review-matrix-ai-automation-block-review-sample", "measure-ai-automation-quality-cost-metrics"]
---

To turn delivery notes into Excel rows with AI, give the model two jobs: identify the document header and extract each line item. Put the results in a review queue and send only approved records to the working spreadsheet. Keep the source page linked to every row. That way, when an image is too faint to read or a number lands in the wrong column, reviewers can catch it before the delivery record is used.

## Design the workbook before picking the model

Suppose a small shop wants to look up deliveries by supplier, item code and date. Some suppliers send text PDFs. Others send scans or photos. Start with a workbook that records what arrived. Leave inventory updates, invoice matching and supplier notifications outside the pilot.

| Sheet | Row represents | Suggested fields |
| --- | --- | --- |
| Delivery notes | One approved document | Internal ID, supplier, original note number, date and restricted link to the source |
| Line items | One position on a note | Delivery note ID, line position, item code, description, quantity, unit and source page |

Keep extraction results in a separate review queue so the team can approve a complete document before its lines enter the workbook. Store note numbers and item codes as text. Excel should preserve an identifier such as `0042` exactly as it appears.

## Walk through an example

On fictional delivery note **A-0042**, a supplier lists two packaging products. The first line reads six boxes. The second reads twelve units, but a faint first digit leads the model to propose two. A positive-number check lets both values through. The reviewer needs the source image to spot the error.

| Line | Item code | Proposed by AI | Review decision |
| --- | --- | --- | --- |
| 1 | BX-01 | 6 boxes | Confirm the quantity and the unit |
| 2 | ET-02 | 2 units | Correct to 12 units after checking the source |

Keep the original proposal, corrected value and reviewer. Ask for a clearer copy if the quantity is still unreadable. Record the first line as six boxes, and convert it to individual pieces only if an approved pack-size mapping exists for that item.

For multi-page notes, verify that every page arrived. Repeated table headings and subtotals can look like line items. A long description may continue on the next page. Number each line and record its source page so reviewers can distinguish a duplicate extraction from a legitimate repeat of the same item code.

## Keep extraction and validation separate

Try reading the text directly from digital PDFs. For scans and photos, test optical character recognition or a model that accepts images. Use AI where suppliers vary the table layout or where a unit label must be matched to a quantity. See the [document extraction guide](/en/blog/ai-document-data-extraction-small-business-guide/) for ways to combine these approaches.

Ask the model for a structured header and a list of line items. Require page references and source snippets for critical fields, and allow missing values. Run explicit checks after extraction:

- Require a supplier and delivery note number before export.
- Check the quantity format and preserve the raw text when decimal separators are ambiguous.
- Map supplier item codes to internal codes only through an approved lookup.
- Send returns, unfamiliar units and unreadable quantities to the review queue.
- Check the lines against the original for omissions and accidental additions.

The NIST generative AI profile provides a voluntary framework for evaluating AI systems and documenting risks. For this pilot, begin with a manually labelled set of delivery notes and log discrepancies by field. [Reference: NIST AI 600-1](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).

## Make re-exporting safe

The same note can arrive as an email attachment and then again in a shared folder. Identify repeat copies of the same file at intake. Then check the supplier and normalised note number while retaining their original forms. If the identifiers match but the content differs, ask a reviewer to distinguish a revised delivery note from a duplicate or a reused number.

Assign stable IDs to approved documents and line items. Rerunning the exporter should produce the same rows. In a simple pilot, build a fresh workbook from the approved register and replace the earlier export only after the new file is complete. Keep manual annotations in a separate file if the team needs them to survive regeneration.

## Test the process before expanding it

- [ ] Include different suppliers, text PDFs, photos and notes with several pages.
- [ ] Compare delivery date, item code, quantity and unit against the source.
- [ ] Test a repeated upload, a renamed copy and an interrupted export.
- [ ] Count missing lines, extra lines, wrong units and quantities that needed correction.
- [ ] Compare the time spent reviewing and handling exceptions with the manual baseline.
- [ ] Name the person responsible for unresolved lines and decide when exporting should pause.

Test frequent supplier formats first, then add the exceptions that cost the team the most time. The [human-review matrix for AI automation](/en/blog/human-review-matrix-ai-automation-block-review-sample/) can help assign approval rules by action.

If your team is copying delivery notes into Excel, we can scope a pilot around representative documents, proven checks and the workbook your team uses. [AI document processing at VBG Labs](/en/services/ai-document-processing/).
