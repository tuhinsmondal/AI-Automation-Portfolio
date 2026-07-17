# Architecture

Node-by-node breakdown of `job-search-automation-workflow.json`.

## 1. Trigger

- **When clicking 'Execute workflow'** — manual trigger. Intended to be swapped for a Schedule Trigger once validated.

## 2. Ingestion

- **Run an Actor and get dataset** (Apify) — runs a job-scraping actor and pulls the resulting dataset of postings.
- **Filter** — removes malformed or irrelevant entries from the raw scrape.

## 3. Deduplication & tracking

- **Read All Jobs** (Google Sheets) — pulls the current state of the tracker sheet.
- **Filter Unprocessed Jobs** (Code) — compares scraped postings against the tracker to exclude anything already logged.
- **Mark Sheet Source** (Set) — tags records with their origin for traceability.
- **Merge** — combines the filtered scrape results with tracker context.
- **Append or update row in sheet** (Google Sheets) — logs new postings to the tracker.

## 4. Fitment scoring (AI Agent #1)

- **AI Agent** + **Anthropic Chat Model** — scores each job description against the master CV across an 8-dimension fitment framework (ATS match, keyword overlap, semantic fit, experience level, seniority, education, domain relevance, etc.), returning a structured score and a boolean gate decision (default threshold: 70%).
- **Edit Fields** (Set) — normalizes the agent's output into consistent fields for downstream nodes.
- **Loop Over Items** (Split in Batches) — processes each scored job one at a time.
- **Switch** — routes each job based on whether it passed the fitment gate.
  - **Below gate** → logged as scored, no further action.
  - **Above gate** → proceeds to CV customization.

## 5. CV customization (AI Agent #2)

- **AI Agent — cv-creator Step A** + **Anthropic Chat Model1** — rewrites CV bullets to match the specific JD, following defined human-writing standards (natural phrasing, no AI-typical tells).
- **CV Fitment Agentic Sub-Workflow** / **Call n8n Workflow Tool** — sub-workflow calls used by the agent to re-run or cross-check fitment scoring as a tool during the rewrite process.
- **Parse CV Output** (Code) — parses the agent's structured JSON output into clean fields for document generation.

## 6. Document generation & delivery

- **Code in JavaScript** — supporting transformation logic (data shaping between steps).
- **Write file** (Code) — writes intermediate output to disk.
- **Execute Command** — shells out to a CLI conversion step (e.g. generating a `.docx` from structured content, or converting formats).
- **Create CV Docx File** (Code) — assembles the final formatted `.docx` using the `docx` npm package.
- **Update row in sheet** (Google Sheets) — marks the tracker entry as CV-generated.
- **Upload a file** (Slack) — delivers the finished, tailored CV directly to Slack.

## Design principles

- **Gate before generate.** Every fitment score is computed before any CV rewriting happens, so compute and writing effort is only spent on roles worth pursuing.
- **Single source of truth.** The Google Sheet tracker prevents duplicate processing and gives a persistent audit trail of every posting evaluated.
- **Structured agent output.** Both AI agents return structured JSON rather than freeform text, so downstream code nodes can parse and act on results deterministically.
- **Human-in-the-loop by design, not by default.** The workflow automates scoring and drafting, but final review and submission remain a deliberate manual step.
