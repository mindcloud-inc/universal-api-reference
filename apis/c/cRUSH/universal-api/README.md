# <img src="https://images.mindcloud.co/apps/icons/brand-logos-1757669599391-20221022-crush-logo_1774465011322.png" alt="CRUSH logo" width="28" height="28"> CRUSH: Universal API

Capture, organize, and analyze voice notes with CRUSH AI

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cRUSH/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://crushthememory.com
- **Vendor API docs:** https://app.crushthememory.com/dashboard

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List API Tokens](actions/list-api-tokens.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cRUSH/actions/list-api-tokens/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [List API Tokens](actions/list-api-tokens.md) | read |  |

### Audio Url

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audio Download URL](actions/get-audio-download-url.md) | read |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [List Folders](actions/list-folders.md) | read |  |

### Folder Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [List Folder Metadata](actions/list-folder-metadata.md) | read |  |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Get Note](actions/get-note.md) | read |  |
| [List Notes](actions/list-notes.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Tags](actions/list-tags.md) | read |  |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read |  |

