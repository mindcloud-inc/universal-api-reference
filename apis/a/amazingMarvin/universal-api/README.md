# <img src="https://images.mindcloud.co/apps/icons/amazing-marvin_1773833262277.png" alt="Amazing Marvin logo" width="28" height="28"> Amazing Marvin: Universal API

Plan tasks, track habits, and manage goals with Marvin

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/amazingMarvin/latest
- **Category:** Productivity / Project Management
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://amazingmarvin.com
- **Vendor API docs:** https://github.com/amazingmarvin/MarvinAPI/wiki/Marvin-API

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Credentials](actions/test-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazingMarvin/actions/test-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves all categories from Amazing Marvin. |

### Child Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Child Items](actions/list-child-items.md) | read | Retrieves open child tasks and projects from Amazing Marvin. |

### Credential Test

| Action | Operation | Description |
| --- | --- | --- |
| [Test Credentials](actions/test-credentials.md) | read | Tests API credentials in Amazing Marvin. |

### Due Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Due Items](actions/list-due-items.md) | read | Retrieves open due tasks and projects from Amazing Marvin. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates an event in Amazing Marvin. |

### Goals

| Action | Operation | Description |
| --- | --- | --- |
| [List Goals](actions/list-goals.md) | read | Retrieves goals from Amazing Marvin. |

### Habit

| Action | Operation | Description |
| --- | --- | --- |
| [Get Habit](actions/get-habit.md) | read | Retrieves a habit and its history from Amazing Marvin. |
| [Update Habit](actions/update-habit.md) | update | Updates habit history in Amazing Marvin. |

### Habits

| Action | Operation | Description |
| --- | --- | --- |
| [List Habits](actions/list-habits.md) | read | Retrieves habits and their history from Amazing Marvin. |

### Kudos

| Action | Operation | Description |
| --- | --- | --- |
| [Get Kudos](actions/get-kudos.md) | read | Retrieves kudos information from Amazing Marvin. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [List Labels](actions/list-labels.md) | read | Retrieves all labels from Amazing Marvin. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a project in Amazing Marvin. |

### Reminder

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Reminders](actions/delete-reminders.md) | delete | Deletes reminders from Amazing Marvin. |
| [Set Reminders](actions/set-reminders.md) | update | Sets one or more reminders in Amazing Marvin. |

### Reward Points

| Action | Operation | Description |
| --- | --- | --- |
| [Claim Reward Points](actions/claim-reward-points.md) | update | Claims reward points in Amazing Marvin. |
| [Spend Reward Points](actions/spend-reward-points.md) | update | Spends reward points in Amazing Marvin. |
| [Unclaim Reward Points](actions/unclaim-reward-points.md) | update | Unclaims reward points in Amazing Marvin. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a task in Amazing Marvin. |
| [Get Tracked Task](actions/get-tracked-task.md) | read | Retrieves the tracked task from Amazing Marvin. |
| [Mark Task Done](actions/mark-task-done.md) | update | Marks a task done in Amazing Marvin. |
| [Track Task Time](actions/track-task-time.md) | update | Starts or stops task time tracking in Amazing Marvin. |

### Task Time Tracks

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Time Tracks](actions/list-task-time-tracks.md) | read | Retrieves task time tracks from Amazing Marvin. |

### Time Blocks

| Action | Operation | Description |
| --- | --- | --- |
| [List Today Time Blocks](actions/list-today-time-blocks.md) | read | Retrieves today's time blocks from Amazing Marvin. |

### Today Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Today Items](actions/list-today-items.md) | read | Retrieves today's scheduled items from Amazing Marvin. |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Information](actions/get-account-information.md) | read | Retrieves account information from Amazing Marvin. |

