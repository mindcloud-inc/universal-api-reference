# <img src="https://images.mindcloud.co/apps/icons/smug-mug_1776799278321.png" alt="SmugMug logo" width="28" height="28"> SmugMug: Universal API

Manage SmugMug photos, albums, folders, and site settings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smugMug/latest
- **Category:** Content & Files / Storage
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.smugmug.com
- **Vendor API docs:** https://api.smugmug.com/api/v2/doc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User](actions/get-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smugMug/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nickname": "Ava Chen"
  }
}'
```

## Actions (20)

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Get Album](actions/get-album.md) | read |  |
| [List Folder Albums](actions/list-folder-albums.md) | read |  |
| [List User Albums](actions/list-user-albums.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Album Highlight Image](actions/get-album-highlight-image.md) | read |  |
| [Get Album Image](actions/get-album-image.md) | read |  |
| [Get Image](actions/get-image.md) | read |  |
| [Get Image Metadata](actions/get-image-metadata.md) | read |  |
| [Get Image Size Details](actions/get-image-size-details.md) | read |  |
| [List Album Images](actions/list-album-images.md) | read |  |
| [List Album Popular Media](actions/list-album-popular-media.md) | read |  |
| [List User Popular Media](actions/list-user-popular-media.md) | read |  |
| [List User Recent Images](actions/list-user-recent-images.md) | read |  |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Folder](actions/get-folder.md) | read |  |
| [Get Folder By ID](actions/get-folder-by-id.md) | read |  |
| [List Folder Folders](actions/list-folder-folders.md) | read |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Node](actions/get-node.md) | read |  |
| [List Child Nodes](actions/list-child-nodes.md) | read |  |
| [List Parent Nodes](actions/list-parent-nodes.md) | read |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Profile](actions/get-user-profile.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read |  |

