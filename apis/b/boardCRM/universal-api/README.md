# <img src="https://images.mindcloud.co/apps/icons/vector-1_1780950801090.png" alt="BoardCRM logo" width="28" height="28"> BoardCRM: Universal API

Manage deals, leads, and customer contacts in BoardCRM

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/boardCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://boardcrm.io
- **Vendor API docs:** https://dev.boardcrm.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Deal Fields](actions/list-deal-fields.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boardCRM/actions/list-deal-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a new deal in BoardCRM. |
| [Create Deals Batch](actions/create-deals-batch.md) | create | Creates multiple deal records in BoardCRM. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes an existing deal from BoardCRM. |
| [Delete Deals Batch](actions/delete-deals-batch.md) | delete | Deletes multiple deal records from BoardCRM. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a single deal from BoardCRM. |
| [Set Deal Field Values](actions/set-deal-field-values.md) | update | Updates field values for a deal in BoardCRM. |
| [Update Deal](actions/update-deal.md) | update | Updates an existing deal in BoardCRM. |

### Deal Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal Comment](actions/create-deal-comment.md) | create | Creates a new comment for a deal in BoardCRM. |

### Deal Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Deals](actions/export-deals.md) | read | Exports deal records from the BoardCRM workspace. |

### Deal Field

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal Field](actions/create-deal-field.md) | create | Creates a new deal field in BoardCRM. |
| [Delete Deal Field](actions/delete-deal-field.md) | delete | Deletes an existing deal field from BoardCRM. |
| [List Deal Fields](actions/list-deal-fields.md) | read | Retrieves custom deal fields from BoardCRM. |
| [Update Deal Field](actions/update-deal-field.md) | update | Updates an existing deal field in BoardCRM. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Lead](actions/delete-lead.md) | delete | Deletes an existing lead from BoardCRM. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a single lead from BoardCRM. |
| [List Leads](actions/list-leads.md) | read | Retrieves lead records from the BoardCRM workspace. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in BoardCRM. |

### Lead Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Leads](actions/export-leads.md) | read | Exports lead records from the BoardCRM workspace. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Change Deal Column](actions/change-deal-column.md) | update | Moves deals between columns in BoardCRM. |

