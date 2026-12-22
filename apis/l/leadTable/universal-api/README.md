# <img src="https://images.mindcloud.co/apps/icons/lead-table_1776951067063.png" alt="LeadTable logo" width="28" height="28"> LeadTable: Universal API

LeadTable is a white-label lead management platform for agencies to manage customers, campaigns, leads, files, and webhook subscriptions through the official LeadTable External API v3.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/leadTable/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lead-table.com
- **Vendor API docs:** https://docs.lead-table.com/guide/leadtable-docs/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check authentication](actions/check-authentication.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/check-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Create campaign](actions/create-campaign.md) | create |  |
| [List customer campaigns](actions/list-customer-campaigns.md) | read |  |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Check authentication](actions/check-authentication.md) | read |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create customer](actions/create-customer.md) | create |  |
| [List customers](actions/list-customers.md) | read |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Attach webhook](actions/attach-webhook.md) | create |  |
| [Detach webhook](actions/detach-webhook.md) | delete |  |
| [Poll webhook event](actions/poll-webhook-event.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Upload lead file](actions/upload-lead-file.md) | create |  |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Create lead](actions/create-lead.md) | create |  |
| [Get lead](actions/get-lead.md) | read |  |
| [List campaign leads](actions/list-campaign-leads.md) | read |  |
| [Search leads by email](actions/search-leads-by-email.md) | read |  |
| [Update lead description](actions/update-lead-description.md) | update |  |
| [Upsert lead field](actions/upsert-lead-field.md) | update |  |

