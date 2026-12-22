# <img src="https://images.mindcloud.co/apps/icons/svgexport-1-1_1777384773332.png" alt="ClickUp logo" width="28" height="28"> ClickUp: Universal API

Manage projects, track tasks, chat with teams, and automate work.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/clickUp/latest
- **Category:** Productivity / Project Management
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://clickup.com
- **Vendor API docs:** https://developer.clickup.com/reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Authorized Workspaces](actions/list-authorized-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/list-authorized-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Attachment](actions/create-task-attachment.md) | create | Uploads a file attachment to a ClickUp task. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List List Custom Fields](actions/list-list-custom-fields.md) | read | View the Custom Fields in a specific List. |

### Custom Field Value

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Custom Field Value](actions/remove-custom-field-value.md) | delete | Remove data from a Custom field on a task. |
| [Set Custom Field Value](actions/set-custom-field-value.md) | update | Add data to a Custom field on a task. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Search Workspace Docs](actions/search-workspace-docs.md) | read | Finds Docs in a ClickUp Workspace. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read | View the Folders in a Space. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new List in a ClickUp Folder. |
| [Create List From Template](actions/create-list-from-template.md) | create | Creates a List in ClickUp from a Folder template. |
| [Get List](actions/get-list.md) | read | Retrieves details for a List from ClickUp. |
| [List Folderless Lists](actions/list-folderless-lists.md) | read | View the Lists without a Folder |
| [List Lists](actions/list-lists.md) | read | View the Lists within a Folder. |

### Task Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Templates](actions/list-task-templates.md) | read | Retrieves task templates from a ClickUp Workspace. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Create a new task. |
| [Create Task From Template](actions/create-task-from-template.md) | create | Creates a task from a ClickUp task template. |
| [Delete Task](actions/delete-task.md) | delete | Delete a task from Workspace. |
| [Get Task](actions/get-task.md) | read | Retrieves details for a task from ClickUp. |
| [List Filtered Team Tasks](actions/list-filtered-team-tasks.md) | read | View the tasks that meet specific criteria from a Workspace. |
| [List Tasks](actions/list-tasks.md) | read | Retrieves tasks from a specific ClickUp List. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in ClickUp. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Authorized Workspaces](actions/list-authorized-workspaces.md) | read | View the Workspaces available to the authenticated user. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves details for a ClickUp Workspace user. |

### Views

| Action | Operation | Description |
| --- | --- | --- |
| [Create List View](actions/create-list-view.md) | create | Creates a new view for a ClickUp List. |
| [Get View Tasks](actions/get-view-tasks.md) | read | Retrieves visible tasks from a ClickUp view. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in ClickUp for selected events. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Delete a configured webhook in ClickUp. |
| [List Webhook](actions/list-webhook.md) | read | Lists a team webhooks in ClickUp for selected events. |
| [Update Webhook](actions/update-webhook.md) | update | Update a configured webhook in ClickUp. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Spaces](actions/list-spaces.md) | read | View the Spaces available in a Workspace. |

