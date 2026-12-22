# <img src="https://images.mindcloud.co/apps/icons/raindrop_1775829026433.png" alt="Raindrop logo" width="28" height="28"> Raindrop: Universal API

Save, organize, search, and share bookmarks, articles, images, and highlights from Raindrop.io.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/raindrop/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://raindrop.io/
- **Vendor API docs:** https://developer.raindrop.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raindrop/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Backup

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Backup](actions/generate-backup.md) | read |  |
| [Get All Backups](actions/get-all-backups.md) | read |  |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create |  |
| [Delete Collection](actions/delete-collection.md) | delete |  |
| [Empty Trash](actions/empty-trash.md) | delete |  |
| [Get Child Collections](actions/get-child-collections.md) | read |  |
| [Get Collection](actions/get-collection.md) | read |  |
| [Get Root Collections](actions/get-root-collections.md) | read |  |
| [Get System Collection Counts](actions/get-system-collection-counts.md) | read |  |
| [Merge Collections](actions/merge-collections.md) | update |  |
| [Remove Empty Collections](actions/remove-empty-collections.md) | update |  |
| [Remove Multiple Collections](actions/remove-multiple-collections.md) | delete |  |
| [Reorder All Collections](actions/reorder-all-collections.md) | update |  |
| [Set Collections Expanded State](actions/set-collections-expanded-state.md) | update |  |
| [Update Collection](actions/update-collection.md) | update |  |

### Collection Cover

| Action | Operation | Description |
| --- | --- | --- |
| [Get Featured Collection Covers](actions/get-featured-collection-covers.md) | read |  |
| [Search Collection Covers](actions/search-collection-covers.md) | read |  |

### Filter

| Action | Operation | Description |
| --- | --- | --- |
| [Get Filters](actions/get-filters.md) | read |  |

### Highlight

| Action | Operation | Description |
| --- | --- | --- |
| [Add Highlight](actions/add-highlight.md) | update |  |
| [Get All Highlights](actions/get-all-highlights.md) | read |  |
| [Get Collection Highlights](actions/get-collection-highlights.md) | read |  |
| [Remove Highlight](actions/remove-highlight.md) | update |  |
| [Update Highlight](actions/update-highlight.md) | update |  |

### Parsed Url

| Action | Operation | Description |
| --- | --- | --- |
| [Parse URL](actions/parse-url.md) | read |  |

### Raindrop

| Action | Operation | Description |
| --- | --- | --- |
| [Create Raindrop](actions/create-raindrop.md) | create |  |
| [Get Raindrop](actions/get-raindrop.md) | read |  |
| [Get Raindrops](actions/get-raindrops.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tags](actions/get-tags.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read |  |
| [Get Public User](actions/get-public-user.md) | read |  |

