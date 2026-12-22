# <img src="https://images.mindcloud.co/apps/icons/kanban-zone_1774887509944.png" alt="Kanban Zone logo" width="28" height="28"> Kanban Zone: Universal API

Manage Kanban boards, cards, comments, metrics, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kanbanZone/latest
- **Category:** Productivity / Project Management
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://kanbanzone.com
- **Vendor API docs:** https://docs.kanbanzone.io/apiReference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Boards](actions/list-boards.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanZone/actions/list-boards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [Get Board](actions/get-board.md) | read | Retrieves a board from Kanban Zone. |
| [List Boards](actions/list-boards.md) | read | Retrieves boards from Kanban Zone. |

### Card

| Action | Operation | Description |
| --- | --- | --- |
| [Add Cards](actions/add-cards.md) | create | Creates cards in Kanban Zone. |
| [Get Card](actions/get-card.md) | read | Retrieves a card from Kanban Zone. |
| [List Cards](actions/list-cards.md) | read | Retrieves cards from Kanban Zone. |
| [Move Card](actions/move-card.md) | update | Moves a card in Kanban Zone. |
| [Update Card](actions/update-card.md) | update | Updates an existing card in Kanban Zone. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card Comment](actions/create-card-comment.md) | create | Creates a card comment in Kanban Zone. |
| [List Card Comments](actions/list-card-comments.md) | read | Retrieves comments for a Kanban Zone card. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Card Metrics](actions/get-card-metrics.md) | read | Retrieves metrics for a Kanban Zone card. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Abandoned Effort Report](actions/get-abandoned-effort-report.md) | read | Retrieves an abandoned effort report from Kanban Zone. |
| [Get Allocation Report](actions/get-allocation-report.md) | read | Retrieves an allocation report from Kanban Zone. |
| [Get Arrival Rate Report](actions/get-arrival-rate-report.md) | read | Retrieves an arrival rate report from Kanban Zone. |
| [Get Cycle Time Report](actions/get-cycle-time-report.md) | read | Retrieves a cycle time report from Kanban Zone. |
| [Get Flow Efficiency Report](actions/get-flow-efficiency-report.md) | read | Retrieves a flow efficiency report from Kanban Zone. |
| [Get Flow Report](actions/get-flow-report.md) | read | Retrieves a flow report from Kanban Zone. |
| [Get Lead Time Report](actions/get-lead-time-report.md) | read | Retrieves a lead time report from Kanban Zone. |
| [Get Throughput Report](actions/get-throughput-report.md) | read | Retrieves a throughput report from Kanban Zone. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Kanban Zone. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Kanban Zone. |
| [Get Webhook Details](actions/get-webhook-details.md) | read | Retrieves a webhook from Kanban Zone. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Kanban Zone. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Kanban Zone. |

