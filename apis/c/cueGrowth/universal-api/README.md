# <img src="https://images.mindcloud.co/apps/icons/cue-growth_1774988657203.png" alt="CueGrowth logo" width="28" height="28"> CueGrowth: Universal API

CueGrowth helps B2B teams automate LinkedIn outreach, lead generation, campaign management, messaging, and webhook-driven integrations through its public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cueGrowth/latest
- **Category:** Marketing / Social Media
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cuegrowth.ai
- **Vendor API docs:** https://cuegrowth.ai/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Campaigns](actions/list-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cueGrowth/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (22)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read |  |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Add Receiver To Campaign](actions/add-receiver-to-campaign.md) | update |  |
| [Bulk Add Receivers To Campaign](actions/bulk-add-receivers-to-campaign.md) | update |  |
| [Get Campaign By Id](actions/get-campaign-by-id.md) | read |  |
| [List Campaigns by Receiver](actions/list-campaigns-by-receiver.md) | read |  |
| [Remove Receiver From Campaign](actions/remove-receiver-from-campaign.md) | update |  |
| [Update Campaign](actions/update-campaign.md) | update |  |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [List Connections](actions/list-connections.md) | read |  |

### Conversations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Inbox](actions/get-inbox.md) | read |  |
| [List Inboxes](actions/list-inboxes.md) | read |  |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Receiver](actions/retrieve-receiver.md) | read |  |

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read |  |
| [Send Message To Inbox](actions/send-message-to-inbox.md) | create |  |
| [Send Message To Receiver](actions/send-message-to-receiver.md) | create |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Get Task Status](actions/get-task-status.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read |  |
| [Retrieve User](actions/retrieve-user.md) | read |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |
| [Get Webhook](actions/get-webhook.md) | read |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |
| [Update Webhook](actions/update-webhook.md) | update |  |

