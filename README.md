# AI Automation Portfolio — n8n + Claude

A collection of AI-powered workflow automations built with **n8n** and **Anthropic Claude**.
Built by Tuhin Subhra Mondal — Senior Program Manager & PMO Leader with 14+ years across
Digital Transformation, RevOps, GTM Strategy, and Sales Ops.

---

## Why This Exists

Most automation portfolios show toy examples. This one is different — every build here
maps to a real operational pain point from enterprise program and revenue management work.

The goal is to demonstrate how AI + automation can replace manual, repetitive work in
GTM, pipeline management, and delivery operations — not just theoretically, but with
working, deployable workflows.

---

## Builds

| Workflow | Category | Status | Description |
|---|---|---|---|
| [CRM Hygiene & Pipeline Intelligence Agent](./workflows/crm-hygiene-agent/) | RevOps / GTM | 🟡 In Progress | Flags stale deals, missing CRM fields, and pipeline anomalies. Delivers daily AI briefings via Slack before pipeline reviews. |
| [Deal Loss Categorization Agent](./workflows/deal-loss-categorization/) | RevOps / GTM | 🟢 Complete | Classifies closed-lost deals into a five-category taxonomy with Claude, then rolls them up into a weekly HTML digest emailed to leadership. |

---

## Tech Stack

- **Workflow engine:** n8n (self-hosted)
- **AI reasoning:** Anthropic Claude API (claude-sonnet-4-6)
- **Integrations:** CRM (HTTP/API), Slack, Email
- **Version control:** GitHub

---

## How to Use These Workflows

1. Download the `.json` file from the relevant workflow folder
2. In n8n: **Workflows → Import from file**
3. Re-link credentials (API keys, Slack token etc.) — credentials are never stored in exports
4. Review and adjust any hardcoded parameters to match your environment
5. Activate

---

## About

Senior Program Manager and PMO leader with 14+ years of experience building and leading
digital transformation, RevOps, and GTM programs across enterprise environments.
Currently building an AI automation practice focused on real operational use cases.

[LinkedIn](https://www.linkedin.com/in/tuhinmondal)

---

## Status Key

🟢 Complete · 🟡 In Progress · ⚪ Planned
