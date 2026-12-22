# <img src="https://images.mindcloud.co/apps/icons/link-ace_1775251445931.png" alt="LinkAce logo" width="28" height="28"> LinkAce: Universal API

LinkAce is an open-source bookmark archive and manager for links, lists, tags, notes, trash, and bulk curation workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/linkAce/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.linkace.org
- **Vendor API docs:** https://api-docs.linkace.org/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Links](actions/list-links.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkAce/actions/list-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in LinkAce. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from LinkAce. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a specific tag from LinkAce. |
| [List Tags](actions/list-tags.md) | read | Retrieves saved bookmark tags from LinkAce. |
| [Search Tags](actions/search-tags.md) | read | Finds tags in LinkAce for link editing. |
| [Update Tag](actions/update-tag.md) | update | Updates an existing tag in LinkAce. |

### Lists

| Action | Operation | Description |
| --- | --- | --- |
| [Create List](actions/create-list.md) | create | Creates a new list in LinkAce. |
| [Delete List](actions/delete-list.md) | delete | Deletes an existing list from LinkAce. |
| [Get List](actions/get-list.md) | read | Retrieves a specific list from LinkAce. |
| [List Lists](actions/list-lists.md) | read | Retrieves saved bookmark lists from LinkAce. |
| [Search Lists](actions/search-lists.md) | read | Finds lists in LinkAce for link editing. |
| [Update List](actions/update-list.md) | update | Updates an existing list in LinkAce. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in LinkAce. |
| [Delete Note](actions/delete-note.md) | delete | Deletes an existing note from LinkAce. |
| [List Notes for Link](actions/list-notes-for-link.md) | read | Retrieves notes for a specific link in LinkAce. |
| [Update Note](actions/update-note.md) | update | Updates an existing note in LinkAce. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Delete Links](actions/bulk-delete-links.md) | delete |  |
| [Bulk Edit Links](actions/bulk-edit-links.md) | update | Updates multiple bookmark links in LinkAce. |
| [Bulk Store Links](actions/bulk-store-links.md) | create | Creates multiple bookmark links in LinkAce. |
| [Clear Trash](actions/clear-trash.md) | delete | Deletes trashed entries from LinkAce for a specific model. |
| [Create Link](actions/create-link.md) | create | Creates a new link in LinkAce. |
| [Delete Link](actions/delete-link.md) | delete | Deletes an existing link from LinkAce. |
| [Get Link](actions/get-link.md) | read | Retrieves a specific link from LinkAce. |
| [List Links](actions/list-links.md) | read | Retrieves saved bookmark links from LinkAce. |
| [List Links for List](actions/list-links-for-list.md) | read | Retrieves links from a specific list in LinkAce. |
| [List Links for Tag](actions/list-links-for-tag.md) | read | Retrieves links for a specific tag in LinkAce. |
| [List Trash Links](actions/list-trash-links.md) | read | Retrieves trashed bookmark links from LinkAce. |
| [Restore Trash Entry](actions/restore-trash-entry.md) | update | Restores a trashed entry in LinkAce. |
| [Search Links](actions/search-links.md) | read | Finds matching bookmark links in LinkAce. |
| [Update Link](actions/update-link.md) | update | Updates an existing link in LinkAce. |

