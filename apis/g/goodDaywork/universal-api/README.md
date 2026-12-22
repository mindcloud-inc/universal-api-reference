# <img src="https://images.mindcloud.co/apps/icons/good-daywork_1774536631129.png" alt="GoodDay.work logo" width="28" height="28"> GoodDay.work: Universal API

Manage projects, tasks, events, CRM, and team collaboration

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goodDaywork/latest
- **Category:** Productivity / Project Management
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.goodday.work
- **Vendor API docs:** https://www.goodday.work/developers/api-v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read | Finds custom fields in the GoodDay.work workspace. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves a single document from GoodDay.work. |
| [List Project Documents](actions/list-project-documents.md) | read | Finds documents in a GoodDay.work project. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in GoodDay.work. |
| [Delete Event](actions/delete-event.md) | delete | Deletes an existing event from GoodDay.work. |
| [Get Event](actions/get-event.md) | read | Retrieves a single event from GoodDay.work. |
| [List Events](actions/list-events.md) | read | Finds events in the GoodDay.work workspace. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in GoodDay.work. |

### Office

| Action | Operation | Description |
| --- | --- | --- |
| [List Offices](actions/list-offices.md) | read | Finds offices in the GoodDay.work workspace. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in GoodDay.work. |
| [Get Project](actions/get-project.md) | read | Retrieves a single project from GoodDay.work. |
| [List Projects](actions/list-projects.md) | read | Finds projects in the GoodDay.work workspace. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in GoodDay.work. |

### Project History

| Action | Operation | Description |
| --- | --- | --- |
| [List Project History](actions/list-project-history.md) | read | Finds history entries for a GoodDay.work project. |

### Skill

| Action | Operation | Description |
| --- | --- | --- |
| [List Skills](actions/list-skills.md) | read | Finds skills in the GoodDay.work workspace. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Statuses](actions/list-statuses.md) | read | Finds statuses in the GoodDay.work workspace. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in GoodDay.work. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from GoodDay.work. |
| [Get Task](actions/get-task.md) | read | Retrieves a single task from GoodDay.work. |
| [List Project Tasks](actions/list-project-tasks.md) | read | Finds tasks in a GoodDay.work project. |
| [List Tag Tasks](actions/list-tag-tasks.md) | read | Finds tasks with a specific GoodDay.work tag. |
| [List User Action Required Tasks](actions/list-user-action-required-tasks.md) | read | Finds tasks requiring action from a GoodDay.work user. |
| [List User Assigned Tasks](actions/list-user-assigned-tasks.md) | read | Finds tasks assigned to a GoodDay.work user. |
| [Update Task Status](actions/update-task-status.md) | update | Updates the status of a GoodDay.work task. |

### Task Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Comment On Task](actions/comment-on-task.md) | create | Creates a comment on a GoodDay.work task. |

### Task Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Messages](actions/list-task-messages.md) | read | Finds messages on a GoodDay.work task. |

### Task Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Types](actions/list-task-types.md) | read | Finds task types in the GoodDay.work workspace. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a single user from GoodDay.work. |
| [List Project Users](actions/list-project-users.md) | read | Finds users in a GoodDay.work project. |
| [List Users](actions/list-users.md) | read | Finds users in the GoodDay.work workspace. |

### User Hourly Rate History

| Action | Operation | Description |
| --- | --- | --- |
| [List User Hourly Rate History](actions/list-user-hourly-rate-history.md) | read | Retrieves hourly rate history from GoodDay.work for a user. |

