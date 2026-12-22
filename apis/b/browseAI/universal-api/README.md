# <img src="https://images.mindcloud.co/apps/icons/logo-browse-ai_1773424852194.png" alt="Browse AI logo" width="28" height="28"> Browse AI: Universal API

Browse AI: Run robots, monitor websites, and manage scraped data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/browseAI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://browse.ai/
- **Vendor API docs:** https://developers.browse.ai/v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Robots](actions/list-robots.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browseAI/actions/list-robots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Bulk Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bulk Run](actions/get-bulk-run.md) | read | Retrieves a bulk run from Browse AI. |
| [List Bulk Runs](actions/list-bulk-runs.md) | read | Retrieves bulk runs from Browse AI. |
| [Start Bulk Run](actions/start-bulk-run.md) | create | Starts a bulk run in Browse AI. |

### Monitor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Monitor](actions/create-monitor.md) | create | Creates a monitor in Browse AI. |
| [Delete Monitor](actions/delete-monitor.md) | delete | Deletes a monitor from Browse AI. |
| [Get Monitor](actions/get-monitor.md) | read | Retrieves a monitor from Browse AI. |
| [List Monitors](actions/list-monitors.md) | read | Retrieves monitors from Browse AI. |
| [Update Monitor](actions/update-monitor.md) | update | Updates an existing monitor in Browse AI. |

### Robot

| Action | Operation | Description |
| --- | --- | --- |
| [Get Robot](actions/get-robot.md) | read | Retrieves a robot from Browse AI. |
| [List Robots](actions/list-robots.md) | read | Retrieves robots from Browse AI. |

### Robot Cookie

| Action | Operation | Description |
| --- | --- | --- |
| [Update Robot Cookies](actions/update-robot-cookies.md) | update | Updates robot cookies in Browse AI. |

### Robot Task

| Action | Operation | Description |
| --- | --- | --- |
| [Get Robot Task](actions/get-robot-task.md) | read | Retrieves a robot task from Browse AI. |
| [List Robot Tasks](actions/list-robot-tasks.md) | read | Retrieves robot tasks from Browse AI. |
| [Run Robot Task](actions/run-robot-task.md) | create | Runs a robot task in Browse AI. |

### System

| Action | Operation | Description |
| --- | --- | --- |
| [Check System Status](actions/check-system-status.md) | read | Retrieves system status from Browse AI. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [List Teams](actions/list-teams.md) | read |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Browse AI. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Browse AI. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Browse AI. |

