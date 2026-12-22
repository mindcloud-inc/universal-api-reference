# <img src="https://images.mindcloud.co/apps/icons/less-annoying-crm_1773749371728.png" alt="Less Annoying CRM logo" width="28" height="28"> Less Annoying CRM: Universal API

Manage contacts, notes, tasks, events, and pipelines

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lessAnnoyingCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lessannoyingcrm.com/
- **Vendor API docs:** https://account.lessannoyingcrm.com/api_docs/v2/Getting_Started/Introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lessAnnoyingCRM/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Calendars

| Action | Operation | Description |
| --- | --- | --- |
| [List Calendars](actions/list-calendars.md) | read |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [Search Contacts](actions/search-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Deals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pipeline Item](actions/create-pipeline-item.md) | create |  |
| [Get Pipeline Item](actions/get-pipeline-item.md) | read |  |
| [List Pipeline Items](actions/list-pipeline-items.md) | read |  |
| [Update Pipeline Item](actions/update-pipeline-item.md) | update |  |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create |  |
| [Get Event](actions/get-event.md) | read |  |
| [List Events](actions/list-events.md) | read |  |
| [Update Event](actions/update-event.md) | update |  |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create |  |
| [List Notes](actions/list-notes.md) | read |  |
| [Update Note](actions/update-note.md) | update |  |

### Pipelines

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipelines](actions/list-pipelines.md) | read |  |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Pipeline Statuses](actions/list-pipeline-statuses.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Get Task](actions/get-task.md) | read |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |
| [List Users](actions/list-users.md) | read |  |

