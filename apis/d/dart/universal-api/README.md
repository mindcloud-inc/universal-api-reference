# <img src="https://images.mindcloud.co/apps/icons/dart-management_1774624573966.png" alt="Dart logo" width="28" height="28"> Dart: Universal API

AI-native project management platform for tasks, docs, comments, views, folders, and dartboards via the Dart Public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dart/latest
- **Category:** Productivity / Project Management
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dartai.com
- **Vendor API docs:** https://app.dartai.com/api/v0/public/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Space Configuration](actions/get-user-space-configuration.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dart/actions/get-user-space-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Task Attachment From Url](actions/add-task-attachment-from-url.md) | create | Adds a URL attachment to a Dart task. |

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [Get Dartboard](actions/get-dartboard.md) | read | Retrieves a dartboard record from Dart. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Comment](actions/create-task-comment.md) | create | Creates a task comment in Dart. |
| [List Task Comments](actions/list-task-comments.md) | read | Retrieves task comments from Dart with pagination. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Doc](actions/create-doc.md) | create | Creates a new doc in Dart. |
| [Delete Doc](actions/delete-doc.md) | delete | Deletes an existing doc from Dart. |
| [Get Doc](actions/get-doc.md) | read | Retrieves a doc record from Dart. |
| [List Docs](actions/list-docs.md) | read | Retrieves docs from Dart with optional title filtering. |
| [Update Doc](actions/update-doc.md) | update | Updates an existing doc in Dart. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Folder](actions/get-folder.md) | read | Retrieves a folder record from Dart. |

### Knowledge Articles

| Action | Operation | Description |
| --- | --- | --- |
| [List Help Center Articles](actions/list-help-center-articles.md) | read | Retrieves help center articles from Dart. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Dart. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Dart. |
| [Get Task](actions/get-task.md) | read | Retrieves a task record from Dart. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Dart with optional filters. |
| [Move Task](actions/move-task.md) | update | Moves a task within a Dart dartboard. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Dart. |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Skill by Title](actions/retrieve-skill-by-title.md) | read | Retrieves a skill from Dart by title. |

### Timesheet Entries

| Action | Operation | Description |
| --- | --- | --- |
| [Add Task Time Tracking Entry](actions/add-task-time-tracking-entry.md) | create | Adds a time tracking entry to a Dart task. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [Get View](actions/get-view.md) | read | Retrieves a view record from Dart. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Space Configuration](actions/get-user-space-configuration.md) | read | Retrieves user space configuration details from Dart. |

