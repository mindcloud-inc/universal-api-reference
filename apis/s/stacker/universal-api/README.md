# <img src="https://images.mindcloud.co/apps/icons/stacker-icon_1777045032630.png" alt="Stacker logo" width="28" height="28"> Stacker: Universal API

Manage Stacker accounts, stacks, objects, fields, and records

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stacker/latest
- **Category:** IT Operations / Database
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://stackerhq.com
- **Vendor API docs:** https://docs.stackerhq.com/stacker/ai-and-automations/open-api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stacker/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts](actions/list-accounts.md) | read | Retrieves accounts from Stacker. |

### Action Button

| Action | Operation | Description |
| --- | --- | --- |
| [List Action Buttons](actions/list-action-buttons.md) | read | Retrieves action buttons for a Stacker object. |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Fields](actions/list-fields.md) | read | Retrieves fields for a Stacker object. |

### Object

| Action | Operation | Description |
| --- | --- | --- |
| [List Objects](actions/list-objects.md) | read | Retrieves objects from Stacker. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Create and Update Records](actions/bulk-create-and-update-records.md) | update | Creates or updates records in a Stacker object. |
| [Create Record](actions/create-record.md) | create | Creates a new record in a Stacker object. |
| [Delete Record](actions/delete-record.md) | delete | Deletes a record from a Stacker object. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from a Stacker object. |
| [Search Records](actions/search-records.md) | read | Finds records in a Stacker object. |
| [Update Record](actions/update-record.md) | update | Updates an existing record in a Stacker object. |

### Stack

| Action | Operation | Description |
| --- | --- | --- |
| [List Stacks](actions/list-stacks.md) | read | Retrieves stacks from Stacker. |

