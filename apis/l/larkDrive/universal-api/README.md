# <img src="https://images.mindcloud.co/apps/icons/lark-drive_1776267152822.png" alt="Lark Drive logo" width="28" height="28"> Lark Drive: Universal API

Browse Lark Drive files and folders

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/larkDrive/latest
- **Category:** Content & Files / Storage
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.larksuite.com
- **Vendor API docs:** https://open.larksuite.com/document

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check File Task](actions/check-file-task.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/larkDrive/actions/check-file-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string"
  }
}'
```

## Actions (11)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tenant Access Token](actions/get-tenant-access-token.md) | create |  |
| [Refresh User Token](actions/refresh-user-token.md) | update |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Copy File](actions/copy-file.md) | create |  |
| [Delete File or Folder](actions/delete-file-or-folder.md) | delete |  |
| [Download File](actions/download-file.md) | read |  |
| [Get File Statistics](actions/get-file-statistics.md) | read |  |
| [List Files](actions/list-files.md) | read |  |
| [Move File or Folder](actions/move-file-or-folder.md) | update |  |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [Get Root Folder Meta](actions/get-root-folder-meta.md) | read |  |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Check File Task](actions/check-file-task.md) | read |  |

