# <img src="https://images.mindcloud.co/apps/icons/renderly_1775843397223.jpeg" alt="Renderly logo" width="28" height="28"> Renderly: Universal API

Create videos, manage templates, upload media, and track renders

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/renderly/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://renderly.video
- **Vendor API docs:** https://renderly.video/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify API Key](actions/verify-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/renderly/actions/verify-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves account details and credits from Renderly. |
| [Verify API Key](actions/verify-api-key.md) | read | Verifies an API key in Renderly. |

### Render Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Render Job](actions/create-render-job.md) | create | Creates a video render job in Renderly. |
| [Get Render Status](actions/get-render-status.md) | read | Retrieves a render job's status from Renderly. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read | Retrieves available video templates from Renderly. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Media](actions/upload-media.md) | create | Creates a media upload URL in Renderly. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook endpoint in Renderly. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook endpoint from Renderly. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves registered webhook endpoints from Renderly. |

