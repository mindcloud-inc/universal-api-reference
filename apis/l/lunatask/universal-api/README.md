# <img src="https://images.mindcloud.co/apps/icons/lunatask_1773948979700.png" alt="Lunatask logo" width="28" height="28"> Lunatask: Universal API

Manage tasks, notes, habits, journals, and relationships

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lunatask/latest
- **Category:** Productivity / Project Management
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://lunatask.app
- **Vendor API docs:** https://lunatask.app/api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Ping](actions/ping.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunatask/actions/ping/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### Habit Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Track Habit Activity](actions/track-habit-activity.md) | create |  |

### Journal Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Journal Entry](actions/create-journal-entry.md) | create |  |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create |  |
| [Delete Note](actions/delete-note.md) | delete |  |
| [List Notes](actions/list-notes.md) | read |  |
| [Update Note](actions/update-note.md) | update |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create |  |
| [Delete Person](actions/delete-person.md) | delete |  |
| [List People](actions/list-people.md) | read |  |
| [Retrieve Person](actions/retrieve-person.md) | read |  |

### Person Timeline Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person Timeline Note](actions/create-person-timeline-note.md) | create |  |

### Ping

| Action | Operation | Description |
| --- | --- | --- |
| [Ping](actions/ping.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create |  |
| [Delete Task](actions/delete-task.md) | delete |  |
| [List Tasks](actions/list-tasks.md) | read |  |
| [Retrieve Task](actions/retrieve-task.md) | read |  |
| [Update Task](actions/update-task.md) | update |  |

