# <img src="https://images.mindcloud.co/apps/icons/redbooth_1773950729478.png" alt="Redbooth logo" width="28" height="28"> Redbooth: Universal API

Redbooth project management API integration for organizations, projects, task lists, tasks, comments, conversations, time entries, search, and web hooks.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/redbooth/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://redbooth.com/
- **Vendor API docs:** https://redbooth.com/api/api-docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Information](actions/get-user-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redbooth/actions/get-user-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a new comment in Redbooth. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Conversation](actions/create-conversation.md) | create | Creates a new conversation in Redbooth. |
| [Delete Conversation](actions/delete-conversation.md) | delete | Deletes an existing conversation from Redbooth. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from Redbooth. |
| [List Conversations](actions/list-conversations.md) | read | Retrieves conversations from Redbooth. |
| [Update Conversation](actions/update-conversation.md) | update | Updates an existing conversation in Redbooth. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations from Redbooth. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Redbooth. |
| [Delete Project](actions/delete-project.md) | delete | Deletes an existing project from Redbooth. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Redbooth. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Redbooth. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in Redbooth. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Finds matching records in your Redbooth account. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in Redbooth. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Redbooth. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Redbooth. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from Redbooth. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Redbooth. |

### Task List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task List](actions/create-task-list.md) | create | Creates a new task list in Redbooth. |
| [Delete Task List](actions/delete-task-list.md) | delete | Deletes an existing task list from Redbooth. |
| [Get Task List](actions/get-task-list.md) | read | Retrieves a task list from Redbooth. |
| [List Task Lists](actions/list-task-lists.md) | read | Retrieves task lists from Redbooth. |
| [Update Task List](actions/update-task-list.md) | update | Updates an existing task list in Redbooth. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Information](actions/get-user-information.md) | read | Retrieves the current user's information from Redbooth. |

