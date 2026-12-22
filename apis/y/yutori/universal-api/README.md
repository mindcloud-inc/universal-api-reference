# <img src="https://images.mindcloud.co/apps/icons/yutori_1776185612734.png" alt="Yutori logo" width="28" height="28"> Yutori: Universal API

Run web agents, browsing tasks, research, and scouts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/yutori/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 27
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://yutori.com
- **Vendor API docs:** https://docs.yutori.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Health](actions/get-health.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yutori/actions/get-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (27)

### Browsing Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Browsing Task](actions/create-browsing-task.md) | create | Creates a Yutori browsing task for an automated web workflow. |
| [Get Browsing Task Status](actions/get-browsing-task-status.md) | read | Retrieves the status and results of a Yutori browsing task. |

### Browsing Task Trajectory

| Action | Operation | Description |
| --- | --- | --- |
| [Download Browsing Task Trajectory](actions/download-browsing-task-trajectory.md) | read | Downloads the trajectory of a completed Yutori browsing task. |

### Chat Completion

| Action | Operation | Description |
| --- | --- | --- |
| [Create Chat Completion](actions/create-chat-completion.md) | create | Creates a chat completion in Yutori. |

### Email Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Update Scout Email Settings](actions/update-scout-email-settings.md) | update | Updates email settings and subscribers for a scout in Yutori. |

### Health

| Action | Operation | Description |
| --- | --- | --- |
| [Get Health](actions/get-health.md) | read | Retrieves the current Yutori API health status. |

### Research Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Research Task](actions/create-research-task.md) | create | Creates a one-time research task in Yutori. |
| [Get Research Task Result](actions/get-research-task-result.md) | read | Retrieves the status and results of a Yutori research task. |

### Scout

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scout](actions/create-scout.md) | create | Creates a new scout in Yutori. |
| [Delete Scout](actions/delete-scout.md) | delete | Deletes an existing scout from Yutori. |
| [Get Scout](actions/get-scout.md) | read | Retrieves details for a specific scout in Yutori. |
| [List Scouts](actions/list-scouts.md) | read | Retrieves scouting tasks for the current Yutori account. |
| [Mark Scout Complete](actions/mark-scout-complete.md) | update | Marks a Yutori scout as complete. |
| [Mark Scout Done](actions/mark-scout-done.md) | update | Marks a Yutori scout as done and archives it. |
| [Partially Update Scout](actions/partially-update-scout.md) | update | Updates specific fields of an existing scout in Yutori. |
| [Pause Scout](actions/pause-scout.md) | update | Pauses an active scout in Yutori. |
| [Restart Scout](actions/restart-scout.md) | update | Restarts an existing scout in Yutori. |
| [Resume Scout](actions/resume-scout.md) | update | Resumes a paused scout in Yutori. |
| [Update Scout](actions/update-scout.md) | update | Updates an existing scout in Yutori. |

### Scout Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Subscribe to Scout](actions/bulk-subscribe-to-scout.md) | create | Creates email subscriptions for a scout in Yutori. |
| [Get Scout Subscriptions](actions/get-scout-subscriptions.md) | read | Retrieves subscriptions for a specific scout in Yutori. |
| [Subscribe to Scout](actions/subscribe-to-scout.md) | create | Creates a subscription for a scout in Yutori. |
| [Unsubscribe from Scout](actions/unsubscribe-from-scout.md) | delete | Deletes a subscription from a scout in Yutori. |

### Scout Update

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Scout Updates](actions/get-all-scout-updates.md) | read | Retrieves updates across all Yutori scouts. |
| [Get Scout Updates](actions/get-scout-updates.md) | read | Retrieves updates for a specific scout in Yutori. |

### Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Usage](actions/get-usage.md) | read | Retrieves Yutori account usage, active scouts, and rate limits. |

### Webhook Test

| Action | Operation | Description |
| --- | --- | --- |
| [Test Scout Webhook](actions/test-scout-webhook.md) | create | Creates a test request for a Yutori scout webhook. |

