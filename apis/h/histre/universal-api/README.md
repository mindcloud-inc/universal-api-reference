# <img src="https://images.mindcloud.co/apps/icons/histre_1776452393207.png" alt="Histre logo" width="28" height="28"> Histre: Universal API

Organize research, notes, highlights, collections, and shared team knowledge in Histre.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/histre/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://histre.com/
- **Vendor API docs:** https://histre.com/features/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve User Settings](actions/retrieve-user-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/histre/actions/retrieve-user-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Auth Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Obtain Auth Tokens](actions/obtain-auth-tokens.md) | read | Obtains authentication tokens from Histre for API access. |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create a New Collection](actions/create-new-collection.md) | create | Creates a new collection in Histre. |
| [Retrieve Collection Details](actions/retrieve-collection-details.md) | read | Retrieves collection details from Histre. |
| [Update Collection Details](actions/update-collection-details.md) | update | Updates collection details in Histre. |

### Collection Delete Result

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a Collection](actions/delete-collection.md) | delete | Deletes a collection from Histre. |

### Collection Note Add Result

| Action | Operation | Description |
| --- | --- | --- |
| [Add Notes to Collections](actions/add-notes-to-collections.md) | update | Adds notes to collections in Histre. |

### Collection Note Remove Result

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Note from Collections](actions/remove-note-from-collections.md) | update | Removes a note from collections in Histre. |

### Collection Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Search for Collections](actions/search-collections.md) | read | Finds collections in Histre by search query. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [List All Collections](actions/list-all-collections.md) | read | Retrieves collections from Histre. |

### Highlight Delete Result

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Highlight](actions/delete-highlight.md) | delete | Deletes a highlight from Histre. |

### Highlight Save Result

| Action | Operation | Description |
| --- | --- | --- |
| [Save Page Highlights](actions/save-page-highlights.md) | create | Creates page highlights in Histre. |

### Highlight Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Search for Highlights](actions/search-highlights.md) | read | Finds highlights in Histre by search query. |

### Highlight Update Result

| Action | Operation | Description |
| --- | --- | --- |
| [Update a Highlight](actions/update-highlight.md) | update | Updates a highlight in Histre. |

### Highlights

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Page Highlights](actions/retrieve-page-highlights.md) | read | Retrieves page highlights from Histre. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve a Note](actions/retrieve-note.md) | read | Retrieves a note from Histre. |

### Note Delete Result

| Action | Operation | Description |
| --- | --- | --- |
| [Delete a Note](actions/delete-note.md) | delete | Deletes a note from Histre. |

### Note Mutation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Notes](actions/create-or-update-notes.md) | create | Creates or updates notes in Histre. |

### Note Search Results

| Action | Operation | Description |
| --- | --- | --- |
| [Search Notes](actions/search-notes.md) | read | Finds notes in Histre by search query. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [List Notes](actions/list-notes.md) | read | Retrieves notes from Histre. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Tags](actions/retrieve-tags.md) | read | Retrieves tags from Histre. |

### User Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve User Settings](actions/retrieve-user-settings.md) | read | Retrieves user settings from Histre. |

