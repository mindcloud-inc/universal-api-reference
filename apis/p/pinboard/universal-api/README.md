# <img src="https://images.mindcloud.co/apps/icons/pinboard_1774372984469.png" alt="Pinboard logo" width="28" height="28"> Pinboard: Universal API

Save, organize, and search bookmarks and notes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pinboard/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pinboard.in
- **Vendor API docs:** https://pinboard.in/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Latest Bookmark Update](actions/get-latest-bookmark-update.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinboard/actions/get-latest-bookmark-update/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get User API Token](actions/get-user-api-token.md) | read |  |

### Bookmark

| Action | Operation | Description |
| --- | --- | --- |
| [Add Bookmark](actions/add-bookmark.md) | create |  |
| [Delete Bookmark](actions/delete-bookmark.md) | delete |  |
| [List All Posts](actions/list-all-posts.md) | read |  |
| [List Posts](actions/list-posts.md) | read |  |
| [List Recent Posts](actions/list-recent-posts.md) | read |  |

### Bookmark Date

| Action | Operation | Description |
| --- | --- | --- |
| [List Post Dates](actions/list-post-dates.md) | read |  |

### Bookmark Update

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Bookmark Update](actions/get-latest-bookmark-update.md) | read |  |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Get Note](actions/get-note.md) | read |  |
| [List Notes](actions/list-notes.md) | read |  |

### Secret

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Secret](actions/get-user-secret.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Tag](actions/delete-tag.md) | delete |  |
| [List Tags](actions/list-tags.md) | read |  |

### Tag Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Suggest Tags For URL](actions/suggest-tags-for-url.md) | read |  |

