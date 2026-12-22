# <img src="https://images.mindcloud.co/apps/icons/ai-wifi_1776880874650.png" alt="AiWifi logo" width="28" height="28"> AiWifi: Universal API

AiWifi: Manage AiWifi webhook configurations, test webhook deliveries, and inspect webhook delivery logs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/aiWifi/latest
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.aiwifi.io
- **Vendor API docs:** https://help.aiwifi.io/en/category/webhook

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get webhook events](actions/get-webhook-events.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aiWifi/actions/get-webhook-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get auth token](actions/get-auth-token.md) | create |  |

### Audit Logs

| Action | Operation | Description |
| --- | --- | --- |
| [Get webhook log](actions/get-webhook-log.md) | read | Retrieves details for a webhook delivery log in AiWifi. |
| [List webhook logs](actions/list-webhook-logs.md) | read | Retrieves webhook delivery logs from AiWifi. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create webhook](actions/create-webhook.md) | create | Creates a new webhook configuration in AiWifi. |
| [Delete webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook configuration from AiWifi. |
| [List webhooks](actions/list-webhooks.md) | read | Retrieves webhook configurations from AiWifi. |
| [Set webhook enabled](actions/set-webhook-enabled.md) | update | Updates whether a webhook is active in AiWifi. |
| [Update webhook](actions/update-webhook.md) | update | Updates an existing webhook configuration in AiWifi. |

### Webhook Events

| Action | Operation | Description |
| --- | --- | --- |
| [Get webhook events](actions/get-webhook-events.md) | read | Retrieves available webhook event types from AiWifi. |
| [Send test webhook event](actions/send-test-webhook-event.md) | create | Sends a test event to a webhook in AiWifi. |

