# <img src="https://images.mindcloud.co/apps/icons/box-api-logo_1784316303050.jpeg" alt="Box logo" width="28" height="28"> Box: Universal API

Connect Box to search content, inspect the authenticated user, and work with files and folders through the Box API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/box/latest
- **Category:** Content & Files / Storage
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.box.com/
- **Vendor API docs:** https://developer.box.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/box/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read |  |
| [Upload File](actions/upload-file.md) | create |  |

### File Version

| Action | Operation | Description |
| --- | --- | --- |
| [Upload File Version](actions/upload-file-version.md) | update |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [Get Folder](actions/get-folder.md) | read |  |
| [Search Folders](actions/search-folders.md) | read |  |

### Folder Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Root Folder Items](actions/list-root-folder-items.md) | read |  |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Commit Upload Session](actions/commit-upload-session.md) | create |  |
| [Create Upload Session](actions/create-upload-session.md) | create |  |

### Upload Part

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Part](actions/upload-part.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |
| [List all webhooks](actions/list-all-webhooks.md) | read |  |

