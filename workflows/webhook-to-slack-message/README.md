# Webhook to Slack Message

**Category:** Utility / Notifications
**Status:** 🟢 Complete
**Built with:** n8n + Slack API

---

## What It Does

A lightweight trigger-to-notification workflow. When an HTTP POST request
hits the webhook endpoint, n8n immediately forwards a message to a
designated Slack channel.

Use cases:
- Alert a Slack channel when an external system fires an event
- Test and validate n8n webhook connectivity
- Foundation pattern for any event-driven Slack notification

---

## Architecture

- Webhook (HTTP POST) → Send Slack Message → #channel

---

## Nodes Used

| Node | Purpose |
|---|---|
| Webhook | Listens for incoming HTTP POST requests |
| Slack — Send a message | Posts a message to a specified Slack channel |

---

## Setup Instructions

1. Import `webhook_to_slack_v1.json` into n8n via **Workflows → Import from file**
2. Re-link your Slack credential under the **Send a message** node
3. Update the target Slack channel ID to your own channel
4. Activate the workflow — n8n will generate a fresh webhook URL
5. Copy the webhook URL from the Webhook node and use it in your external trigger

---

## Credentials Required

| Credential | Type | Used For |
|---|---|---|
| Slack OAuth Token | Slack API (Bot) | Posting messages to Slack channel |

> ⚠️ Credentials are never stored in the JSON export.
> Re-link manually after every import.

---

## Files

| File | Description |
|---|---|
| `webhook_to_slack_v1.json` | Sanitised n8n workflow export |
| `README.md` | This file |

---

## Version History

| Version | Date | Notes |
|---|---|---|
| v1 | June 2026 | Initial build — webhook trigger to Slack message |
