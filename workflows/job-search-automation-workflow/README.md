# Job Search Automation Workflow

An agentic n8n pipeline that scrapes job postings, scores fitment against a master CV using Claude, auto-tailors the CV only for roles that clear a fitment gate, generates a formatted `.docx`, and delivers it to Slack — with zero manual tailoring per application.

Built as Case Study #1 in a broader AI-augmentation learning path applied to real GTM/RevOps and PMO operating experience.

---

## What it does

```
Scrape job postings (Apify)
        │
        ▼
Filter out already-tracked roles
        │
        ▼
Log new roles to Google Sheets tracker
        │
        ▼
AI Agent: score fitment vs. master CV (8-dimension model, 70% pass gate)
        │
        ├── Below gate ──> log score, stop (no CV writing wasted), loop back
        │
        └── Above gate ──▼
                 AI Agent: rewrite CV bullets to match the JD
                          │
                          ▼
                 Parse structured output
                          │
                          ▼
                 Generate formatted .docx
                          │
                          ▼
                 Update tracker + upload to gmail + send email with CV and job link
```

## Why this exists

Manually tailoring a CV for every job posting doesn't scale, and skipping tailoring gets filtered out before a human ever reads it. This workflow removes the tradeoff: every posting gets scored for fit first, and CV rewriting effort is only spent on roles worth pursuing.

## Stack

- **[n8n](https://n8n.io)** — workflow orchestration
- **[Apify](https://apify.com)** — job listing scraping
- **Google Sheets** — application tracker / dedupe store
- **Anthropic Claude API** — fitment scoring agent + CV rewrite agent
- **Gmail** — delivery of the final tailored CV + Job link

## Repo contents

| Path | Description |
|---|---|
| `workflows/job-search-automation-workflow.json` | The sanitized, importable n8n workflow |
| `docs/setup.md` | Step-by-step setup and credential configuration |
| `docs/architecture.md` | Node-by-node breakdown of the workflow logic |
| `assets/` | Diagrams / screenshots (optional, add your own) |

## Quick start

1. Import `workflows/job-search-automation-workflow.json` into your n8n instance.
2. Set up the four required credentials (Apify, Google Sheets, Anthropic, Slack) — see [`docs/setup.md`](docs/setup.md).
3. Point the Google Sheets nodes at your own tracker sheet.
4. Replace the master CV reference used by the fitment-scoring agent with your own.
5. Run manually first to validate the fitment gate threshold before automating on a schedule.

See [`docs/setup.md`](docs/setup.md) for full details.

## Security note

The workflow JSON in this repo has been sanitized: all credential references have been replaced with placeholders (`REPLACE_WITH_YOUR_CREDENTIAL_ID`). You must connect your own Apify, Google Sheets, Anthropic, and Slack credentials after import. No API keys, tokens, or personal data are included in this repository.

## License

MIT — see [`LICENSE`](LICENSE).

## Author

**Tuhin Subhra Mondal** — Program Manager / PMO leader (14+ years) building AI-augmented operations systems.
[LinkedIn](https://www.linkedin.com/) · Case study writeup on LinkedIn (link your post here)
