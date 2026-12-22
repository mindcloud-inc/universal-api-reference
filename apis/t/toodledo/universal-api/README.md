# <img src="https://images.mindcloud.co/apps/icons/toodledo_1773677018875.png" alt="Toodledo logo" width="28" height="28"> Toodledo: Universal API

Toodledo: Manage tasks, notes, outlines, and custom lists

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/toodledo/latest
- **Category:** Productivity / Project Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.toodledo.com/
- **Vendor API docs:** https://api.toodledo.com/3/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Collaborator

| Action | Operation | Description |
| --- | --- | --- |
| [List Collaborators](actions/list-collaborators.md) | read | Retrieves collaborators from Toodledo. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lists](actions/create-lists.md) | create | Creates lists in Toodledo. |
| [Delete Lists](actions/delete-lists.md) | delete | Deletes existing lists from Toodledo. |
| [List Deleted Lists](actions/list-deleted-lists.md) | read | Retrieves deleted lists from Toodledo. |
| [List Lists](actions/list-lists.md) | read | Retrieves lists from Toodledo. |
| [Update Lists](actions/update-lists.md) | update | Updates existing lists in Toodledo. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Notes](actions/create-notes.md) | create | Creates notes in Toodledo. |
| [Delete Notes](actions/delete-notes.md) | delete | Deletes existing notes from Toodledo. |
| [List Deleted Notes](actions/list-deleted-notes.md) | read | Retrieves deleted notes from Toodledo. |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from Toodledo. |
| [Update Notes](actions/update-notes.md) | update | Updates existing notes in Toodledo. |

### Outline

| Action | Operation | Description |
| --- | --- | --- |
| [Create Outlines](actions/create-outlines.md) | create | Creates outlines in Toodledo. |
| [Delete Outlines](actions/delete-outlines.md) | delete | Deletes existing outlines from Toodledo. |
| [List Deleted Outlines](actions/list-deleted-outlines.md) | read | Retrieves deleted outlines from Toodledo. |
| [List Outlines](actions/list-outlines.md) | read | Retrieves outlines from Toodledo. |
| [Update Outlines](actions/update-outlines.md) | update | Updates existing outlines in Toodledo. |

### Row

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rows](actions/create-rows.md) | create | Creates rows in Toodledo. |
| [Delete Rows](actions/delete-rows.md) | delete | Deletes existing rows from Toodledo. |
| [List Deleted Rows](actions/list-deleted-rows.md) | read | Retrieves deleted rows from Toodledo. |
| [List Rows](actions/list-rows.md) | read | Retrieves rows from Toodledo. |
| [Update Rows](actions/update-rows.md) | update | Updates existing rows in Toodledo. |

### Saved Search

| Action | Operation | Description |
| --- | --- | --- |
| [List Saved Searches](actions/list-saved-searches.md) | read | Retrieves saved searches from Toodledo. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tasks](actions/create-tasks.md) | create | Creates tasks in Toodledo. |
| [Delete Tasks](actions/delete-tasks.md) | delete | Deletes existing tasks from Toodledo. |
| [List Deleted Tasks](actions/list-deleted-tasks.md) | read | Retrieves deleted tasks from Toodledo. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Toodledo. |
| [Reassign Task](actions/reassign-task.md) | update | Reassigns a task to a collaborator in Toodledo. |
| [Share Task](actions/share-task.md) | update | Shares a task with a collaborator in Toodledo. |
| [Update Tasks](actions/update-tasks.md) | update | Updates existing tasks in Toodledo. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves account details from Toodledo. |

