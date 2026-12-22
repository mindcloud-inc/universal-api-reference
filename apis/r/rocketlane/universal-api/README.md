# <img src="https://images.mindcloud.co/apps/icons/3052908458180-f318530a91fe13584e70-512_1773776870938.png" alt="Rocketlane logo" width="28" height="28"> Rocketlane: Universal API

Manage Rocketlane projects, tasks, conversations, and time entries

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rocketlane/latest
- **Category:** Productivity / Project Management
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://rocketlane.com
- **Vendor API docs:** https://developer.rocketlane.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketlane/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a comment in Rocketlane. |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes a comment from Rocketlane. |
| [Get Comment](actions/get-comment.md) | read | Retrieves a comment from Rocketlane. |
| [List Comments](actions/list-comments.md) | read | Lists comments in Rocketlane. |
| [Update Comment](actions/update-comment.md) | update | Updates a comment in Rocketlane. |

### Conversation

| Action | Operation | Description |
| --- | --- | --- |
| [Add Conversation Members](actions/add-conversation-members.md) | update | Adds members to a conversation in Rocketlane. |
| [Create Conversation](actions/create-conversation.md) | create | Creates a conversation in Rocketlane. |
| [Get Conversation](actions/get-conversation.md) | read | Retrieves a conversation from Rocketlane. |
| [List Conversations](actions/list-conversations.md) | read | Lists conversations in Rocketlane. |
| [Remove Conversation Members](actions/remove-conversation-members.md) | update | Removes members from a conversation in Rocketlane. |
| [Update Conversation](actions/update-conversation.md) | update | Updates a conversation in Rocketlane. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Lists invoices in Rocketlane. |

### Phase

| Action | Operation | Description |
| --- | --- | --- |
| [Create Phase](actions/create-phase.md) | create | Creates a phase in Rocketlane. |
| [Delete Phase](actions/delete-phase.md) | delete | Deletes a phase from Rocketlane. |
| [Get Phase](actions/get-phase.md) | read | Retrieves a phase from Rocketlane. |
| [List Phases](actions/list-phases.md) | read | Lists phases in Rocketlane. |
| [Update Phase](actions/update-phase.md) | update | Updates a phase in Rocketlane. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Members](actions/add-project-members.md) | update | Adds members to a project in Rocketlane. |
| [Archive Project](actions/archive-project.md) | update | Archives a project in Rocketlane. |
| [Create Project](actions/create-project.md) | create | Creates a project in Rocketlane. |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Rocketlane. |
| [Import Project Template](actions/import-project-template.md) | update | Imports a project template into Rocketlane. |
| [List Projects](actions/list-projects.md) | read | Lists projects in Rocketlane. |
| [Remove Project Members](actions/remove-project-members.md) | update | Removes members from a project in Rocketlane. |
| [Update Project](actions/update-project.md) | update | Updates a project in Rocketlane. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Add Task Assignees](actions/add-task-assignees.md) | update | Adds assignees to a task in Rocketlane. |
| [Add Task Dependencies](actions/add-task-dependencies.md) | update | Adds dependencies to a task in Rocketlane. |
| [Create Task](actions/create-task.md) | create | Creates a task in Rocketlane. |
| [Delete Task](actions/delete-task.md) | delete | Deletes a task from Rocketlane. |
| [Get Task](actions/get-task.md) | read | Retrieves a task from Rocketlane. |
| [List Tasks](actions/list-tasks.md) | read | Lists tasks in Rocketlane. |
| [Move Task To Phase](actions/move-task-to-phase.md) | update | Moves a task to a phase in Rocketlane. |
| [Remove Task Assignees](actions/remove-task-assignees.md) | update | Removes assignees from a task in Rocketlane. |
| [Remove Task Dependencies](actions/remove-task-dependencies.md) | update | Removes dependencies from a task in Rocketlane. |
| [Update Task](actions/update-task.md) | update | Updates a task in Rocketlane. |

### Time Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Time Entry](actions/get-time-entry.md) | read | Retrieves a time entry from Rocketlane. |
| [List Time Entries](actions/list-time-entries.md) | read | Lists time entries in Rocketlane. |
| [Search Time Entries](actions/search-time-entries.md) | read | Searches time entries in Rocketlane. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Rocketlane. |
| [List Users](actions/list-users.md) | read | Lists users in Rocketlane. |

