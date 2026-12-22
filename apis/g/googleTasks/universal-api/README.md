# <img src="https://images.mindcloud.co/apps/icons/google-tasks_1772219460914.png" alt="Google Tasks logo" width="28" height="28"> Google Tasks: Universal API

Capture tasks, organize lists, track deadlines, and manage work anywhere.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleTasks/latest
- **Category:** Productivity / Project Management
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developers.google.com/workspace/tasks
- **Vendor API docs:** https://developers.google.com/workspace/tasks/reference/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Task Lists](actions/list-task-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleTasks/actions/list-task-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (6)

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Google Tasks. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Google Tasks. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Google Tasks. |
| [List Tasks](actions/list-tasks.md) | read | Finds tasks in a Google Tasks list. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Google Tasks. |

### Task List

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Lists](actions/list-task-lists.md) | read | Finds task lists in Google Tasks. |

