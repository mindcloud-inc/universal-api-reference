# <img src="https://images.mindcloud.co/apps/icons/checkvist_1774020617637.png" alt="Checkvist logo" width="28" height="28"> Checkvist: Universal API

Manage checklists, tasks, notes, and due dates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/checkvist/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://checkvist.com
- **Vendor API docs:** https://checkvist.com/auth/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkvist/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Checklists

| Action | Operation | Description |
| --- | --- | --- |
| [Create Checklist](actions/create-checklist.md) | create | Creates a checklist in Checkvist. |
| [Delete Checklist](actions/delete-checklist.md) | delete | Deletes a checklist from Checkvist. |
| [Get Checklist](actions/get-checklist.md) | read | Retrieves a checklist from Checkvist. |
| [List Checklists](actions/list-checklists.md) | read | Retrieves checklists from Checkvist. |
| [Update Checklist](actions/update-checklist.md) | update | Updates a checklist in Checkvist. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Note](actions/create-task-note.md) | create | Creates a task note in Checkvist. |
| [Delete Task Note](actions/delete-task-note.md) | delete | Deletes a task note from Checkvist. |
| [List Task Notes](actions/list-task-notes.md) | read | Retrieves task notes from Checkvist. |
| [Update Task Note](actions/update-task-note.md) | update | Updates a task note in Checkvist. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Change Task Status](actions/change-task-status.md) | update | Updates a task status in Checkvist. |
| [Create Task](actions/create-task.md) | create | Creates a task in Checkvist. |
| [Delete Task](actions/delete-task.md) | delete | Deletes a task from Checkvist. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Checkvist. |
| [Import Tasks](actions/import-tasks.md) | create | Imports tasks into a checklist in Checkvist. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Checkvist. |
| [Set Repeating Task](actions/set-repeating-task.md) | update | Sets repeating task details in Checkvist. |
| [Update Task](actions/update-task.md) | update | Updates a task in Checkvist. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Checkvist. |

