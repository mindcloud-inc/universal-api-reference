# <img src="https://images.mindcloud.co/apps/icons/wrike_1773265933598.png" alt="Wrike logo" width="28" height="28"> Wrike: Universal API

Wrike: Manage tasks, projects, and collaborative work management data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wrike/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.wrike.com
- **Vendor API docs:** https://developers.wrike.com/overview/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Tasks](actions/list-tasks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wrike/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Attachment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Access URL for Attachment](actions/get-access-url-for-attachment.md) | read | Retrieves an access URL for a Wrike attachment. |
| [List Attachments](actions/list-attachments.md) | read | Finds attachments in Wrike. |
| [List Task Attachments](actions/list-task-attachments.md) | read | Finds attachments on a Wrike task. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task Comment](actions/create-task-comment.md) | create | Creates a new comment on a Wrike task. |
| [List Comments](actions/list-comments.md) | read | Finds comments in Wrike. |
| [List Task Comments](actions/list-task-comments.md) | read | Finds comments on a Wrike task. |
| [Update Comment](actions/update-comment.md) | update | Updates an existing comment in Wrike. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read | Finds contacts in Wrike. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read | Finds custom fields in Wrike. |

### Dependency

| Action | Operation | Description |
| --- | --- | --- |
| [List Task Dependencies](actions/list-task-dependencies.md) | read | Finds dependencies for a Wrike task. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in a Wrike folder. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes an existing folder from Wrike. |
| [List Folder Children](actions/list-folder-children.md) | read | Finds child folders in a Wrike folder. |
| [List Folders](actions/list-folders.md) | read | Finds folders in Wrike. |
| [List Space Folders](actions/list-space-folders.md) | read | Finds folders in a Wrike space. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in Wrike. |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Get Space](actions/get-space.md) | read | Retrieves a space from Wrike by ID. |
| [List Spaces](actions/list-spaces.md) | read | Finds spaces in Wrike. |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Task](actions/create-task.md) | create | Creates a new task in a Wrike folder. |
| [Delete Task](actions/delete-task.md) | delete | Deletes an existing task from Wrike. |
| [List Folder Tasks](actions/list-folder-tasks.md) | read | Finds tasks in a Wrike folder. |
| [List Space Tasks](actions/list-space-tasks.md) | read | Finds tasks in a Wrike space. |
| [List Tasks](actions/list-tasks.md) | read | Finds tasks in Wrike. |
| [Update Task](actions/update-task.md) | update | Updates an existing task in Wrike. |

