# Deal Loss Categorization Agent

**Category:** RevOps / GTM
**Status:** 🟢 Complete
**Built with:** n8n + Anthropic Claude API + Google Sheets + Gmail

---

## What It Does

Runs against a CRM export and automatically:

- Pulls all deals from a Google Sheet and filters down to `Closed-Lost` opportunities
- Uses Claude to classify each lost deal into one of five taxonomy categories — Pricing Objection, Feature Gap, Competitor Win, Timing/Budget Freeze, or Poor Fit — with a confidence score and rationale
- Writes the classification back to the source sheet (append-or-update, matched on `deal_id`)
- Aggregates the classified deals with a second Claude pass into a weekly GTM digest — category breakdown, rep breakdown, cross-cutting synthesis, product signals, and watch flags
- Formats the digest as a styled HTML email and sends it via Gmail

---

## Problem It Solves

Closed-lost reasons are usually buried in free-text rep notes that nobody reads at scale.
This agent turns unstructured loss notes into a consistent taxonomy, then rolls that up into
a leadership-ready weekly digest — surfacing pricing pressure, competitive threats, and product
gaps before they show up as a trend nobody noticed.

---

## Architecture

- Manual Trigger → Google Sheets (read) → Filter (`stage = Closed-Lost`) → Loop Over Items →
  Claude (classify deal) → Parse/Validate JSON → Google Sheets (append/update) → loop continues
- On loop completion → Aggregate → Claude (generate weekly digest) → Format HTML email → Gmail (send)

---

## Nodes Used

| Node | Purpose |
|---|---|
| Manual Trigger | Starts the workflow on demand |
| Google Sheets — Get row(s) | Reads deal records from the CRM export sheet |
| Filter | Keeps only `Closed-Lost` deals |
| Loop Over Items | Batches deals through the classification pass one at a time |
| Edit Fields | Builds the per-deal classification prompt |
| Basic LLM Chain + Anthropic Chat Model | Classifies each deal into the loss-reason taxonomy |
| Code (Parse LLM Output) | Parses/validates the Claude JSON response, guards against malformed output |
| Google Sheets — Append or update row | Writes classification results back to the sheet |
| Aggregate | Collects all classified deals into a single array |
| Basic LLM Chain1 + Anthropic Chat Model2 | Generates the weekly digest (aggregation, insights, synthesis) |
| Code (Format Message) | Renders the digest JSON into a styled HTML email |
| Gmail — Send a message | Delivers the digest to the configured recipient |

---

## Setup Instructions

1. Import `deal_loss_categorization_v1.json` into n8n via **Workflows → Import from file**
2. Re-link the **Google Sheets OAuth2** credential on both Google Sheets nodes
3. Re-link the **Anthropic API** credential on both Chat Model nodes
4. Re-link the **Gmail OAuth2** credential on the Send a message node, and set your recipient address
5. Point the Google Sheets nodes at your own CRM export sheet (`documentId` / `sheetName`)
6. Run manually, or wire a Schedule Trigger in front of it for a recurring weekly digest

---

## Credentials Required

| Credential | Type | Used For |
|---|---|---|
| Google Sheets OAuth2 | Google OAuth | Reading deals and writing classification results |
| Anthropic API Key | Anthropic API | Claude classification and digest generation |
| Gmail OAuth2 | Google OAuth | Sending the weekly digest email |

> ⚠️ Credentials are never stored in the JSON export.
> Re-link manually after every import.

---

## Files

| File | Description |
|---|---|
| `deal_loss_categorization_v1.json` | n8n workflow export — import this into n8n |
| `README.md` | This file |

---

## Version History

| Version | Date | Notes |
|---|---|---|
| v1 | July 2026 | Initial build — closed-lost classification pipeline + weekly digest email |
