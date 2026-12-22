# <img src="https://images.mindcloud.co/apps/icons/images-7_1774905344872.png" alt="Myphoner logo" width="28" height="28"> Myphoner: Universal API

Manage Myphoner lists, leads, calls, and webhooks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/myphoner/latest
- **Category:** Support / Contact Center
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.myphoner.com
- **Vendor API docs:** https://www.myphoner.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myphoner/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Information](actions/get-call-information.md) | read | Retrieves details for a call from Myphoner. |

### Column

| Action | Operation | Description |
| --- | --- | --- |
| [List Columns for List](actions/list-columns-for-list.md) | read | Retrieves column information for a list in Myphoner. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Lead](actions/archive-lead.md) | update | Archives an existing lead in Myphoner. |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in a Myphoner list. |
| [Delegate Lead](actions/delegate-lead.md) | update | Delegates or claims a lead in Myphoner. |
| [Find Leads](actions/find-leads.md) | read | Finds leads in Myphoner by field values. |
| [Get Lead](actions/get-lead.md) | read | Retrieves details for a lead from Myphoner. |
| [List Leads in List](actions/list-leads-in-list.md) | read | Retrieves leads from a list in Myphoner. |
| [Mark Lead as Loser](actions/mark-lead-as-loser.md) | update | Marks a lead as a loser in Myphoner. |
| [Mark Lead as Winner](actions/mark-lead-as-winner.md) | update | Marks a lead as a winner in Myphoner. |
| [Mark Lead for Call Back](actions/mark-lead-for-call-back.md) | update | Marks a lead for call back in Myphoner. |
| [Migrate Lead](actions/migrate-lead.md) | update | Moves a lead to another list in Myphoner. |
| [Search Leads](actions/search-leads.md) | read | Searches for leads in Myphoner by query. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Myphoner. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in Myphoner. |
| [Get List](actions/get-list.md) | read | Retrieves details for a list from Myphoner. |
| [List Lists](actions/list-lists.md) | read | Retrieves all existing lists from Myphoner. |

### List Statistics

| Action | Operation | Description |
| --- | --- | --- |
| [Get List Statistics](actions/get-list-statistics.md) | read | Retrieves lead statistics for a list in Myphoner. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook subscription from Myphoner. |

