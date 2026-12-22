# <img src="https://images.mindcloud.co/apps/icons/snapchat-lead-generation_1774474575784.png" alt="Snapchat Lead Generation logo" width="28" height="28"> Snapchat Lead Generation: Universal API

Create and manage Snapchat lead generation forms, webhook integrations, lead generation creatives, and lead generation ads through the Snapchat Marketing API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/snapchatLeadGeneration/latest
- **Category:** Marketing / Advertising
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://forbusiness.snapchat.com
- **Vendor API docs:** https://developers.snap.com/api/marketing-api/Ads-API/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lead Generation Forms](actions/list-lead-generation-forms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapchatLeadGeneration/actions/list-lead-generation-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "adAccountId": "string"
  }
}'
```

## Actions (9)

### Ad

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead Generation Ad](actions/create-lead-generation-ad.md) | create | Creates a lead generation ad in Snapchat Lead Generation. |

### Creative

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead Generation Creative](actions/create-lead-generation-creative.md) | create | Creates a lead generation creative in Snapchat Lead Generation. |

### Lead Generation Form

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead Generation Form](actions/create-lead-generation-form.md) | create | Creates a lead generation form in Snapchat Lead Generation. |
| [Get Lead Generation Form](actions/get-lead-generation-form.md) | read | Retrieves a lead generation form from Snapchat Lead Generation. |
| [List Lead Generation Forms](actions/list-lead-generation-forms.md) | read | Retrieves lead generation forms from Snapchat Lead Generation. |

### Webhook Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Integration](actions/create-webhook-integration.md) | create | Creates a webhook integration in Snapchat Lead Generation. |
| [Delete Webhook Integration](actions/delete-webhook-integration.md) | delete | Deletes a webhook integration from Snapchat Lead Generation. |
| [List Webhook Integrations](actions/list-webhook-integrations.md) | read | Retrieves webhook integrations for a form in Snapchat Lead Generation. |

### Webhook Test Event

| Action | Operation | Description |
| --- | --- | --- |
| [Send Test Lead Data](actions/send-test-lead-data.md) | create | Sends test lead data in Snapchat Lead Generation. |

