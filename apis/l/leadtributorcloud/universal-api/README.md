# <img src="https://images.mindcloud.co/apps/icons/leadtributor512x512_1775142314671.png" alt="leadtributor.cloud logo" width="28" height="28"> leadtributor.cloud: Universal API

Manage leads, commissions, notes, forms, markets, brokerages, and attachments in leadtributor.cloud.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leadtributorcloud/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://leadtributor.cloud
- **Vendor API docs:** https://developer.leadtributor.cloud/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test API Access](actions/test-api-access.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadtributorcloud/actions/test-api-access/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Announce Lead Attachment Upload](actions/announce-lead-attachment-upload.md) | create | Creates an attachment upload request for a lead in leadtributor.cloud. |

### Brokerage

| Action | Operation | Description |
| --- | --- | --- |
| [Offer Lead On Market](actions/offer-lead-on-market.md) | create | Creates a brokerage to offer a lead on a market in leadtributor.cloud. |

### Commission

| Action | Operation | Description |
| --- | --- | --- |
| [Commission Lead](actions/commission-lead.md) | create | Creates a commission for a lead in leadtributor.cloud. |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Test API Access](actions/test-api-access.md) | read | Retrieves an API access test result from leadtributor.cloud. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from leadtributor.cloud. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in leadtributor.cloud. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from leadtributor.cloud. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads owned by your company in leadtributor.cloud. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in leadtributor.cloud. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [List All Lead Notes](actions/list-all-lead-notes.md) | read | Retrieves notes for all leads in leadtributor.cloud. |
| [List Lead Notes](actions/list-lead-notes.md) | read | Retrieves notes for a lead in leadtributor.cloud. |

