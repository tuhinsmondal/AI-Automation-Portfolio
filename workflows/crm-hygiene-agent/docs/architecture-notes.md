# Architecture Notes

## CRM Hygiene & Pipeline Intelligence Agent

### Design Decisions

- **Trigger:** Daily schedule (n8n Schedule node) — runs before morning standup / pipeline review
- **CRM fetch:** HTTP Request node with API key auth — generic enough to work with HubSpot, Salesforce, or Pipedrive
- **AI layer:** Anthropic Claude via HTTP Request node (`api.anthropic.com/v1/messages`) — reasons over deal data, returns structured hygiene flags
- **Output:** Slack message (primary), email (secondary)

### Key Patterns Used

- Scheduled trigger → API call → LLM reasoning → multi-channel output
- Filter node with Luxon date expressions for staleness detection
- Claude prompt structured to return consistent JSON flags for downstream routing

### Credentials (never in JSON exports)

- Anthropic API key
- CRM API key
- Slack Bot token

### Known Limitations / Next Steps

- Currently uses mock CRM data — real CRM API connection in progress
- Slack message formatting to be improved with Block Kit
- Email output node not yet wired
