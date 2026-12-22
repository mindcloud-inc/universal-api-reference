# <img src="https://images.mindcloud.co/apps/icons/attio_1773087038316.png" alt="Attio logo" width="28" height="28"> Attio: Universal API

Manage records, lists, notes, tasks, and meetings in Attio

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/attio/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://attio.com
- **Vendor API docs:** https://docs.attio.com/rest-api/endpoint-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Objects](actions/list-objects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/attio/actions/list-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Get List](actions/get-list.md) | read | Retrieves a list from Attio. |
| [List All Lists](actions/list-all-lists.md) | read | Retrieves lists from Attio. |

### List Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Assert List Entry by Parent](actions/assert-list-entry-by-parent.md) | update | Creates or updates a list entry in Attio by parent record. |
| [Create Entry](actions/create-entry.md) | create | Creates a list entry in Attio. |
| [Delete List Entry](actions/delete-list-entry.md) | delete | Deletes a list entry from Attio. |
| [Get List Entry](actions/get-list-entry.md) | read | Retrieves a list entry from Attio. |
| [List Entries](actions/list-entries.md) | read | Retrieves list entries from Attio. |
| [Update List Entry](actions/update-list-entry.md) | update | Updates a list entry in Attio. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a note in Attio. |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from Attio. |

### Object

| Action | Operation | Description |
| --- | --- | --- |
| [Get Object](actions/get-object.md) | read | Retrieves an object from Attio. |
| [List Objects](actions/list-objects.md) | read | Retrieves objects from Attio. |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Assert Record](actions/assert-record.md) | update | Creates or updates a record in Attio by matching attribute. |
| [Delete Record](actions/delete-record.md) | delete | Deletes a record from Attio. |
| [Get Record](actions/get-record.md) | read | Retrieves a record from Attio. |
| [List Records](actions/list-records.md) | read | Retrieves records from Attio. |
| [Search Records](actions/search-records.md) | read | Finds records in Attio by fuzzy search. |
| [Update Record](actions/update-record.md) | update | Updates a record in Attio. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a task in Attio. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Attio. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Attio. |
| [Update Task](actions/update-task.md) | update | Updates a task in Attio. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Attio. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Attio. |

