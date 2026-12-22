# <img src="https://images.mindcloud.co/apps/icons/samply_1774875474417.png" alt="Samply logo" width="28" height="28"> Samply: Universal API

Share audio projects, players, files, comments, and webhooks in Samply.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/samply/latest
- **Category:** Content & Files / Storage
- **Actions:** 34
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://samply.app
- **Vendor API docs:** https://docs.samply.app/api/introduction.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Projects](actions/list-projects.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/samply/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (34)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create |  |
| [List Comments](actions/list-comments.md) | read |  |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete |  |
| [Get File](actions/get-file.md) | read |  |
| [Rename File](actions/rename-file.md) | update |  |

### File Download

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Download URL](actions/get-file-download-url.md) | read |  |

### File Upload Request

| Action | Operation | Description |
| --- | --- | --- |
| [Request File Upload](actions/request-file-upload.md) | create |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Add Items To Folder](actions/add-items-to-folder.md) | update |  |
| [Create Folder](actions/create-folder.md) | create |  |
| [List Folders](actions/list-folders.md) | read |  |
| [Remove Items From Folder](actions/remove-items-from-folder.md) | update |  |
| [Rename Folder](actions/rename-folder.md) | update |  |

### Player

| Action | Operation | Description |
| --- | --- | --- |
| [Create Player](actions/create-player.md) | create |  |
| [Create Private Player](actions/create-private-player.md) | create |  |
| [Create Public Player](actions/create-public-player.md) | create |  |
| [Disable Player Downloads (Tenant-Limited)](actions/disable-player-downloads.md) | update |  |
| [Enable Player Downloads](actions/enable-player-downloads.md) | update |  |
| [Get Player](actions/get-player.md) | read |  |
| [List Players](actions/list-players.md) | read |  |
| [Publish Player](actions/publish-player.md) | update |  |
| [Rename Player](actions/rename-player.md) | update |  |
| [Unpublish Player](actions/unpublish-player.md) | update |  |
| [Update Player](actions/update-player.md) | update |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read |  |
| [List Projects](actions/list-projects.md) | read |  |
| [Rename Project](actions/rename-project.md) | update |  |
| [Update Project](actions/update-project.md) | update |  |

### Project Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Items](actions/list-project-items.md) | read |  |

### Stack

| Action | Operation | Description |
| --- | --- | --- |
| [Add Items To Stack](actions/add-items-to-stack.md) | update |  |
| [Create Stack](actions/create-stack.md) | create |  |
| [Remove Items From Stack](actions/remove-items-from-stack.md) | update |  |
| [Rename Stack](actions/rename-stack.md) | update |  |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create |  |
| [Delete Webhook](actions/delete-webhook.md) | delete |  |

