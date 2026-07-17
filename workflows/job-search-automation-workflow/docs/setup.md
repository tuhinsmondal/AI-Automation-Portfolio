# Setup Guide

## Prerequisites

- A running n8n instance (self-hosted or n8n Cloud), version compatible with the LangChain-based nodes (`@n8n/n8n-nodes-langchain`)
- Accounts / API access for:
  - [Apify](https://apify.com) — for the job-scraping actor
  - Google Sheets (OAuth2) — for the application tracker
  - [Anthropic API](https://console.anthropic.com) — for the fitment and CV-rewrite agents
  - Slack (with a bot token or OAuth app) — for delivering the final CV

## 1. Import the workflow

In n8n: **Workflows → Import from File** → select `workflows/job-search-automation-workflow.json`.

The workflow will import in an inactive state, and every credential field will show as unset (placeholders were stripped during sanitization).

## 2. Connect credentials

Go through each of the following nodes and attach your own credential:

| Node | Credential type | Notes |
|---|---|---|
| `Run an Actor and get dataset` | Apify API | Point to your chosen job-scraping actor |
| `Append or update row in sheet` | Google Sheets OAuth2 | Your tracker spreadsheet |
| `Read All Jobs` | Google Sheets OAuth2 | Same tracker spreadsheet |
| `Update row in sheet` | Google Sheets OAuth2 | Same tracker spreadsheet |
| `Anthropic Chat Model` | Anthropic API | Used by the fitment-scoring agent |
| `Anthropic Chat Model1` | Anthropic API | Used by the CV-rewrite agent |
| `Upload a file` | Slack API | Channel/DM where tailored CVs get delivered |

## 3. Set up your Google Sheet tracker

Create a sheet with (at minimum) these columns:

- Job title
- Company
- Source URL
- Date found
- Fitment score
- Status (e.g. `pending`, `scored`, `below_gate`, `cv_generated`, `applied`)

Update the Google Sheets node parameters to point at your sheet's ID and tab name.

## 4. Supply your master CV

The fitment-scoring agent (`AI Agent`) and the CV-rewrite agent (`AI Agent — cv-creator Step A`) both need a reference to your master CV content. Update the relevant prompt/parameter fields with your own CV text or a reference to where it's stored.

## 5. Set your fitment gate threshold

The default gate is 70% — only postings scoring at or above this threshold proceed to CV rewriting. Adjust this in the `Switch` node logic if you want a stricter or looser cutoff.

## 6. Test manually before automating

Run the workflow once via the manual trigger (`When clicking 'Execute workflow'`) against a small batch of job postings. Confirm:

- Jobs are logged correctly to the tracker
- Fitment scores look reasonable against roles you already know are a good/bad fit
- The generated `.docx` renders correctly
- The Slack upload lands in the right channel

## 7. (Optional) Move to a scheduled trigger

Once validated, you can replace the manual trigger with a Schedule Trigger node to run this on a cadence (e.g. daily).

## Troubleshooting

- **Docx generation fails** — check the `Execute Command` node has access to whatever CLI tool it shells out to (e.g. `soffice`/LibreOffice) for any PDF/docx conversion step, and that it's installed on the machine running n8n.
- **Agent output doesn't parse** — the `Parse CV Output` code node expects a specific JSON shape from the CV-rewrite agent. If you change the agent's system prompt, check this parsing step still matches the output format.
- **Duplicate job entries** — verify the `Filter Unprocessed Jobs` code node's dedupe logic matches how your tracker sheet identifies unique postings (usually by URL or a composite key).
