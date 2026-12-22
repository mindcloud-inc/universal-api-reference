# <img src="https://images.mindcloud.co/apps/icons/fabric_1775570557131.png" alt="Fabric logo" width="28" height="28"> Fabric: Universal API

Fabric API integration for workspaces, spaces, resources, memories, tags, uploads, search, and related content-management operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fabric/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://fabric.so
- **Vendor API docs:** https://developers.fabric.so/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Workspace](actions/get-workspace.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fabric/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Bookmark

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bookmark](actions/create-bookmark.md) | create | Creates a new bookmark in Fabric. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Comments](actions/list-comments.md) | read | Retrieves comments for a resource from Fabric. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Create File](actions/create-file.md) | create | Creates a new file in Fabric. |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a new folder in Fabric. |

### Memory

| Action | Operation | Description |
| --- | --- | --- |
| [Create Memory](actions/create-memory.md) | create | Creates a new memory in Fabric. |
| [Delete Memory](actions/delete-memory.md) | delete | Deletes a memory from Fabric. |
| [Get Memory](actions/get-memory.md) | read | Retrieves a memory from Fabric. |
| [Search Memories](actions/search-memories.md) | read | Finds memories in Fabric by semantic and keyword search. |
| [Update Memory](actions/update-memory.md) | update | Updates an existing memory in Fabric. |

### Memory Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Memory Job](actions/get-memory-job.md) | read | Retrieves a memory job from Fabric. |

### Notepad

| Action | Operation | Description |
| --- | --- | --- |
| [Create Notepad](actions/create-notepad.md) | create | Creates a new notepad in Fabric. |

### Notepad Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Notepad Content](actions/get-notepad-content.md) | read | Retrieves notepad content from Fabric. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Resources](actions/delete-resources.md) | delete | Deletes resources from Fabric. |
| [Get Resource](actions/get-resource.md) | read | Retrieves a resource from Fabric. |
| [List Resources](actions/list-resources.md) | read | Finds resources in Fabric by metadata filters. |
| [Recover Resources](actions/recover-resources.md) | update | Recovers deleted resources in Fabric. |
| [Update Resource](actions/update-resource.md) | update | Updates an existing resource in Fabric. |

### Resource Position

| Action | Operation | Description |
| --- | --- | --- |
| [Reorder Resources](actions/reorder-resources.md) | update | Reorders resources in Fabric. |

### Resource Root

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource Root](actions/get-resource-root.md) | read | Retrieves a resource root from Fabric. |
| [List Resource Roots](actions/list-resource-roots.md) | read | Retrieves resource roots from Fabric. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search](actions/search.md) | read | Finds resources in Fabric by keyword or semantic search. |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Create Space](actions/create-space.md) | create | Creates a new space in Fabric. |
| [Delete Space](actions/delete-space.md) | delete | Deletes a space from Fabric. |
| [List Spaces](actions/list-spaces.md) | read | Retrieves spaces from Fabric. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Subscription](actions/get-user-subscription.md) | read | Retrieves your subscription from Fabric. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in Fabric. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Fabric. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Get Upload URL](actions/get-upload-url.md) | read | Retrieves an upload URL from Fabric. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get My Profile](actions/get-my-profile.md) | read | Retrieves your profile from Fabric. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workspace](actions/create-workspace.md) | create |  |
| [Delete Workspace](actions/delete-workspace.md) | delete |  |
| [Get Workspace](actions/get-workspace.md) | read |  |
| [List Workspaces](actions/list-workspaces.md) | read |  |
| [Update Workspace](actions/update-workspace.md) | update |  |

### Workspace Deletion Confirmation

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm Workspace Deletion](actions/confirm-workspace-deletion.md) | create |  |

