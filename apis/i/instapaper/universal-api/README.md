# <img src="https://images.mindcloud.co/apps/icons/instapaper_1774549349192.png" alt="Instapaper logo" width="28" height="28"> Instapaper: Universal API

Save, organize, and read articles with Instapaper

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/instapaper/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.instapaper.com/
- **Vendor API docs:** https://www.instapaper.com/developers/v1/full-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Credentials](actions/verify-credentials.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instapaper/actions/verify-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Add Bookmark](actions/add-bookmark.md) | create |  |
| [Archive Bookmark](actions/archive-bookmark.md) | update |  |
| [Delete Bookmark](actions/delete-bookmark.md) | delete |  |
| [Get Bookmark Text](actions/get-bookmark-text.md) | read |  |
| [List Bookmarks](actions/list-bookmarks.md) | read |  |
| [Move Bookmark](actions/move-bookmark.md) | update |  |
| [Star Bookmark](actions/star-bookmark.md) | update |  |
| [Unarchive Bookmark](actions/unarchive-bookmark.md) | update |  |
| [Unstar Bookmark](actions/unstar-bookmark.md) | update |  |
| [Update Bookmark Read Progress](actions/update-bookmark-read-progress.md) | update |  |

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create |  |
| [Delete Folder](actions/delete-folder.md) | delete |  |
| [List Folders](actions/list-folders.md) | read |  |
| [Reorder Folders](actions/reorder-folders.md) | update |  |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bookmark Highlight](actions/create-bookmark-highlight.md) | create |  |
| [Delete Highlight](actions/delete-highlight.md) | delete |  |
| [List Bookmark Highlights](actions/list-bookmark-highlights.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Credentials](actions/verify-credentials.md) | read |  |

