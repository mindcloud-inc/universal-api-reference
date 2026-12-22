# <img src="https://images.mindcloud.co/apps/icons/teamhood_1774644205617.png" alt="Teamhood logo" width="28" height="28"> Teamhood: Universal API

Manage Teamhood workspaces, boards, rows, items, attachments, users, logs, and timelogs through the Teamhood REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/teamhood/latest
- **Category:** Productivity / Project Management
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://teamhood.com
- **Vendor API docs:** https://api-mindcloud1.teamhood.com/swagger/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Workspaces](actions/list-workspaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamhood/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Attachments

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Attachment](actions/delete-attachment.md) | delete | Deletes an attachment from Teamhood. |
| [Download Attachment Content](actions/download-attachment-content.md) | read | Downloads uploaded attachment content from Teamhood. |
| [Get Attachment](actions/get-attachment.md) | read | Retrieves attachment metadata from Teamhood by ID. |
| [List Item Attachments](actions/list-item-attachments.md) | read | Retrieves attachments for a Teamhood item. |

### Board

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Boards](actions/list-workspace-boards.md) | read | Retrieves boards for a Teamhood workspace. |

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [List Board Rows](actions/list-board-rows.md) | read | Retrieves rows for a Teamhood board. |
| [List Board Templates](actions/list-board-templates.md) | read | Retrieves available board templates from Teamhood. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Query Items](actions/query-items.md) | read | Finds items in Teamhood by query filters. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create | Creates a new item in Teamhood. |
| [Delete Item](actions/delete-item.md) | delete | Deletes an existing item from Teamhood. |
| [Get Item](actions/get-item.md) | read | Retrieves item details from Teamhood by ID. |
| [List Item Activities](actions/list-item-activities.md) | read | Retrieves Teamhood item activities for a board and time range. |
| [List Timelogs](actions/list-timelogs.md) | read | Retrieves timelogs from Teamhood by request filters. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in Teamhood. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Board Statuses](actions/list-board-statuses.md) | read | Retrieves statuses for a Teamhood board. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves all available users from Teamhood. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves workspace details from Teamhood by ID. |
| [List Workspaces](actions/list-workspaces.md) | read | Retrieves all accessible workspaces from Teamhood. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Templates](actions/list-workspace-templates.md) | read | Retrieves available workspace templates from Teamhood. |

