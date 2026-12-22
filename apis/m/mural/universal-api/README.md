# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-03-24-at-14_1774373326970.png" alt="Mural logo" width="28" height="28"> Mural: Universal API

Create murals, manage rooms, and use collaboration templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mural/latest
- **Category:** Productivity / Project Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.mural.co
- **Vendor API docs:** https://developers.mural.co/public/reference/intro

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mural/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder in Room](actions/create-folder-in-room.md) | create | Creates a new folder in a Mural room. |
| [List Folders for Room](actions/list-folders-for-room.md) | read | Finds folders in Mural for a room. |

### Mural

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mural](actions/create-mural.md) | create | Creates a new mural in Mural. |
| [Create Mural from Template](actions/create-mural-from-template.md) | create | Creates a new mural in Mural from a template. |
| [Duplicate Mural](actions/duplicate-mural.md) | create | Creates a new mural in Mural by duplicating another mural. |
| [Export Mural to File](actions/export-mural-to-file.md) | create | Creates a new mural export in Mural. |
| [Get Mural](actions/get-mural.md) | read | Retrieves a mural from Mural by ID. |
| [List Murals for Room](actions/list-murals-for-room.md) | read | Finds murals in Mural for a room. |
| [List Murals for Workspace](actions/list-murals-for-workspace.md) | read | Finds murals in Mural for a workspace. |
| [List Recently Opened Murals for Workspace](actions/list-recently-opened-murals-for-workspace.md) | read | Finds recently opened murals in Mural for a workspace. |
| [Search Murals](actions/search-murals.md) | read | Finds murals in Mural by search query. |
| [Update Mural](actions/update-mural.md) | update | Updates an existing mural in Mural. |

### Room

| Action | Operation | Description |
| --- | --- | --- |
| [Create Room](actions/create-room.md) | create | Creates a new room in Mural. |
| [Get Room](actions/get-room.md) | read | Retrieves a room from Mural by ID. |
| [List Open Rooms for Workspace](actions/list-open-rooms-for-workspace.md) | read | Finds open rooms in Mural for a workspace. |
| [List Rooms for Workspace](actions/list-rooms-for-workspace.md) | read | Finds rooms in Mural for a workspace. |
| [Search Rooms](actions/search-rooms.md) | read | Finds rooms in Mural by search query. |
| [Update Room](actions/update-room.md) | update | Updates an existing room in Mural. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Default and Custom Templates for Workspace](actions/list-default-and-custom-templates-for-workspace.md) | read | Finds default and custom templates in Mural for a workspace. |
| [List Recent Templates for Workspace](actions/list-recent-templates-for-workspace.md) | read | Finds recent templates in Mural for a workspace. |

### Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get Export URL](actions/get-export-url.md) | read | Retrieves a mural export URL from Mural. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Mural. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace](actions/get-workspace.md) | read | Retrieves a workspace from Mural by ID. |
| [List Workspaces](actions/list-workspaces.md) | read | Finds workspaces in Mural for the current user. |

