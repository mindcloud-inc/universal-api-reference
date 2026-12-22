# <img src="https://images.mindcloud.co/apps/icons/locu_1774980415338.png" alt="Locu logo" width="28" height="28"> Locu: Universal API

Locu is a focused work workspace for tasks, notes, meetings, timers, and sessions, with a public REST API for managing that data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/locu/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://locu.app
- **Vendor API docs:** https://locu.app/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/locu/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session Activity](actions/create-session-activity.md) | create | Creates a new task activity in a Locu session. |
| [Delete Session Activity](actions/delete-session-activity.md) | delete | Deletes an existing session activity from Locu. |
| [List Activities](actions/list-activities.md) | read | Retrieves a paginated list of session activities from Locu. |
| [List Session Activities](actions/list-session-activities.md) | read | Retrieves activities for a specific session from Locu. |
| [Update Session Activity](actions/update-session-activity.md) | update | Updates an existing session activity in Locu. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in Locu. |
| [Delete Note](actions/delete-note.md) | delete | Deletes an existing note from Locu. |
| [Get Note](actions/get-note.md) | read | Retrieves a single note by ID from Locu. |
| [List Notes](actions/list-notes.md) | read | Retrieves a paginated list of notes from Locu. |
| [Update Note](actions/update-note.md) | update | Updates an existing note in Locu. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Timer](actions/cancel-timer.md) | delete | Deletes the current timer from Locu. |
| [Continue Timer](actions/continue-timer.md) | update | Updates the Locu timer by resuming it. |
| [Get Timer State](actions/get-timer-state.md) | read | Retrieves the current timer state from Locu. |
| [Pause Timer](actions/pause-timer.md) | update | Updates the Locu timer by pausing it. |
| [Start Timer](actions/start-timer.md) | create | Starts a new session timer in Locu. |
| [Stop Timer](actions/stop-timer.md) | update | Updates the Locu timer by stopping it. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Locu. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Locu. |
| [Get Project](actions/get-project.md) | read | Retrieves a single project by ID from Locu. |
| [List Projects](actions/list-projects.md) | read | Retrieves a paginated list of projects from Locu. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Locu. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create | Creates a new work session in Locu. |
| [Delete Session](actions/delete-session.md) | delete | Deletes an existing session from Locu. |
| [Get Session](actions/get-session.md) | read | Retrieves a single session by ID from Locu. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves a paginated list of sessions from Locu. |
| [Update Session](actions/update-session.md) | update | Updates an existing session in Locu. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Locu. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Locu. |
| [Get Task](actions/get-task.md) | read | Retrieves a single task by ID from Locu. |
| [List Subtasks](actions/list-subtasks.md) | read | Retrieves subtasks for a task from Locu. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves a paginated list of tasks from Locu. |
| [List Tasks By Section](actions/list-tasks-by-section.md) | read | Retrieves tasks organized by section from Locu. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Locu. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the authenticated user and workspace from Locu. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Locu. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a single webhook by ID from Locu. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a paginated list of webhooks from Locu. |
| [Rotate Webhook Secret](actions/rotate-webhook-secret.md) | update | Updates a webhook by rotating its secret in Locu. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Locu. |

### Webhook Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhook Deliveries](actions/list-webhook-deliveries.md) | read | Retrieves recent webhook deliveries from Locu. |

