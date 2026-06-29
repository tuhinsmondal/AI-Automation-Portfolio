# CRM Hygiene & Pipeline Intelligence Agent

**Category:** RevOps / GTM
**Status:** 🟡 In Progress
**Built with:** n8n + Anthropic Claude API

---

## What It Does

Runs on a daily schedule and automatically:

- Pulls open deals from the CRM via API
- Uses Claude to reason over deal health — flags stale deals, missing fields, and hygiene gaps
- Identifies pipeline anomalies before weekly GTM and forecast reviews
- Delivers a structured AI briefing to Slack (and optionally email)

---

## Problem It Solves

Manual CRM hygiene is one of the highest-friction tasks in any RevOps function.
Deals go stale, fields go blank, and forecast reviews get derailed by data quality issues.
This agent automates the detection and surfaces it before humans even open the CRM.

---

## Architecture

- Schedule Trigger → CRM API (HTTP Node) → Filter/Transform → Claude AI Reasoning → Slack / Email Output

---

## Credentials Required

Before running this workflow, re-link the following in n8n:

| Credential | Type | Used For |
|---|---|---|
| Anthropic API Key | HTTP Header Auth | Claude AI reasoning node |
| CRM API Key | HTTP Header Auth | Deal data fetch |
| Slack Bot Token | Slack OAuth | Slack notification output |

---

## Files

| File | Description |
|---|---|
| `crm_hygiene_agent_v1.json` | n8n workflow export — import this into n8n |

---

## Version History

| Version | Date | Notes |
|---|---|---|
| v1 | June 2026 | Initial build — core hygiene detection and Slack output |
