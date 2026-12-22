# <img src="https://images.mindcloud.co/apps/icons/memdotai-logo_1773431978782.jpeg" alt="Mem logo" width="28" height="28"> Mem: Universal API

Capture notes, search ideas, and manage collections in Mem

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mem/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://get.mem.ai
- **Vendor API docs:** https://docs.mem.ai/api-reference/overview/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Notes](actions/list-notes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mem/actions/list-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Mem. |
| [Delete Collection](actions/delete-collection.md) | delete | Deletes an existing collection from Mem. |
| [Get Collection](actions/get-collection.md) | read | Retrieves a collection from Mem. |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from Mem. |
| [Search Collections](actions/search-collections.md) | read | Finds collections in Mem by search query. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in Mem. |
| [Delete Note](actions/delete-note.md) | delete | Deletes an existing note from Mem. |
| [Get Note](actions/get-note.md) | read | Retrieves a note from Mem. |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from Mem. |
| [Search Notes](actions/search-notes.md) | read | Finds notes in Mem by search query. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Mem It](actions/mem-it.md) | create | Creates a note in Mem from raw input. |

