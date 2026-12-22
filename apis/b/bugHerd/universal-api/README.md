# <img src="https://images.mindcloud.co/apps/icons/bug-herd_1782741403862.png" alt="BugHerd logo" width="28" height="28"> BugHerd: Universal API

Website feedback and bug tracking for development teams.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bugHerd/latest
- **Category:** Support / Ticketing
- **Actions:** 37
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bugherd.com
- **Vendor API docs:** https://docs.bugherd.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Show Organization](actions/show-organization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bugHerd/actions/show-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (37)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attachment From URL](actions/create-attachment-from-url.md) | create | Creates a task attachment from a URL in BugHerd. |
| [List Attachments](actions/list-attachments.md) | read | Retrieves attachments from a BugHerd task. |
| [Show Attachment](actions/show-attachment.md) | read | Retrieves an attachment from a BugHerd task. |
| [Upload Attachment](actions/upload-attachment.md) | create | Uploads an attachment to a BugHerd task. |

### Column

| Action | Operation | Description |
| --- | --- | --- |
| [Create Column](actions/create-column.md) | create | Creates a new column in a BugHerd project. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a comment on a BugHerd task. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from a BugHerd task. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Show Organization](actions/show-organization.md) | read | Retrieves organization details from BugHerd. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Attachment](actions/delete-attachment.md) | delete | Deletes an attachment from a BugHerd task. |
| [Delete Project](actions/delete-project.md) | delete | Deletes a project from BugHerd. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from BugHerd. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from BugHerd. |
| [List Columns](actions/list-columns.md) | read | Retrieves columns from a BugHerd project. |
| [List Members](actions/list-members.md) | read | Retrieves members from BugHerd. |
| [List User Projects](actions/list-user-projects.md) | read | Retrieves projects for a BugHerd user. |
| [List User Tasks](actions/list-user-tasks.md) | read | Retrieves tasks for a BugHerd user. |
| [List Users](actions/list-users.md) | read | Retrieves users from BugHerd. |
| [Show Column](actions/show-column.md) | read | Retrieves a column from a BugHerd project. |
| [Update Column](actions/update-column.md) | update | Updates an existing column in a BugHerd project. |
| [Update Project](actions/update-project.md) | update | Updates an existing project in BugHerd. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in BugHerd. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in BugHerd. |
| [List Active Projects](actions/list-active-projects.md) | read | Retrieves active projects from BugHerd. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from BugHerd. |
| [Show Project](actions/show-project.md) | read | Retrieves a project from BugHerd. |

### Project Client

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Client](actions/add-project-client.md) | create | Adds a client to a BugHerd project. |

### Project Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Project Member](actions/add-project-member.md) | create | Adds a member to a BugHerd project. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in BugHerd. |
| [List Archived Tasks](actions/list-archived-tasks.md) | read | Retrieves archived tasks from a BugHerd project. |
| [List Feedback Tasks](actions/list-feedback-tasks.md) | read | Retrieves feedback tasks from a BugHerd project. |
| [List Taskboard Tasks](actions/list-taskboard-tasks.md) | read | Retrieves taskboard tasks from a BugHerd project. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from a BugHerd project. |
| [Show Task By Global ID](actions/show-task-by-global-id.md) | read | Retrieves a BugHerd task by global ID. |
| [Show Task By Local Task ID](actions/show-task-by-local-task-id.md) | read | Retrieves a BugHerd task by local task ID. |
| [Show Task By Project ID](actions/show-task-by-project-id.md) | read | Retrieves a task from a BugHerd project. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in BugHerd. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from BugHerd. |

