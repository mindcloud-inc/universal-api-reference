# <img src="https://images.mindcloud.co/apps/icons/readwise_1773849623765.png" alt="Readwise logo" width="28" height="28"> Readwise: Universal API

Readwise lets users save, review, sync, and export reading highlights and Reader documents.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/readwise/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 43
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://readwise.io
- **Vendor API docs:** https://readwise.io/reader_api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Validate Connection](actions/validate-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/readwise/actions/validate-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (43)

### Authentication

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Connection](actions/validate-connection.md) | read | Validates the connected Readwise access token. |

### Book

| Action | Operation | Description |
| --- | --- | --- |
| [Export Highlights](actions/export-highlights.md) | read | Retrieves books and highlights from Readwise. |
| [Get Book](actions/get-book.md) | read | Retrieves a book from the Readwise library. |
| [List Books](actions/list-books.md) | read | Retrieves books from the Readwise library. |

### Book Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Book Tag](actions/add-book-tag.md) | create | Creates a new tag for a Readwise book. |
| [Get Book Tag](actions/get-book-tag.md) | read | Retrieves a tag from a Readwise book. |
| [Remove Book Tag](actions/remove-book-tag.md) | delete | Deletes a tag from a Readwise book. |
| [Update Book Tag](actions/update-book-tag.md) | update | Updates an existing tag on a Readwise book. |

### Highlight

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tags To Reader Highlight](actions/add-tags-to-reader-highlight.md) | update | Adds tags to a highlight in Readwise Reader. |
| [Create Highlights](actions/create-highlights.md) | create | Creates new highlights in the Readwise library. |
| [Create Reader Highlight](actions/create-reader-highlight.md) | create | Creates a new highlight in Readwise Reader. |
| [Delete Highlight](actions/delete-highlight.md) | delete | Deletes an existing highlight from Readwise. |
| [Get Highlight](actions/get-highlight.md) | read | Retrieves a highlight from the Readwise library. |
| [Get Reader Document Highlights](actions/get-reader-document-highlights.md) | read | Retrieves highlights for a Readwise Reader document. |
| [List Highlights](actions/list-highlights.md) | read | Retrieves highlights from the Readwise library. |
| [Remove Tags From Reader Highlight](actions/remove-tags-from-reader-highlight.md) | update | Removes tags from a highlight in Readwise Reader. |
| [Search Readwise Highlights](actions/search-readwise-highlights.md) | read | Finds highlights in Readwise by semantic search. |
| [Set Reader Highlight Notes](actions/set-reader-highlight-notes.md) | update | Updates notes on a Readwise Reader highlight. |
| [Update Highlight](actions/update-highlight.md) | update | Updates an existing highlight in Readwise. |
| [Update Readwise Highlight With Tags](actions/update-readwise-highlight-with-tags.md) | update | Updates a Readwise highlight and its tags. |

### Highlight Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Add Highlight Tag](actions/add-highlight-tag.md) | create | Creates a new tag for a Readwise highlight. |
| [Get Highlight Tag](actions/get-highlight-tag.md) | read | Retrieves a tag from a Readwise highlight. |
| [Remove Highlight Tag](actions/remove-highlight-tag.md) | delete | Deletes a tag from a Readwise highlight. |
| [Update Highlight Tag](actions/update-highlight-tag.md) | update | Updates an existing tag on a Readwise highlight. |

### Reader Document

| Action | Operation | Description |
| --- | --- | --- |
| [Add Tags To Reader Document](actions/add-tags-to-reader-document.md) | update | Adds tags to a document in Readwise Reader. |
| [Bulk Update Reader Documents](actions/bulk-update-reader-documents.md) | update | Updates multiple documents in Readwise Reader. |
| [Create Reader Document](actions/create-reader-document.md) | create | Creates a new document in Readwise Reader. |
| [Delete Reader Document](actions/delete-reader-document.md) | delete | Deletes an existing document from Readwise Reader. |
| [Edit Reader Document Metadata](actions/edit-reader-document-metadata.md) | update | Updates metadata for documents in Readwise Reader. |
| [Get Reader Document](actions/get-reader-document.md) | read | Retrieves a document from Readwise Reader. |
| [Get Reader Document Details](actions/get-reader-document-details.md) | read | Retrieves detailed document information from Readwise Reader. |
| [List Reader Documents](actions/list-reader-documents.md) | read | Retrieves documents from the Readwise Reader library. |
| [Move Reader Documents](actions/move-reader-documents.md) | update | Updates document locations in Readwise Reader. |
| [Remove Tags From Reader Document](actions/remove-tags-from-reader-document.md) | update | Removes tags from a document in Readwise Reader. |
| [Save Document To Reader](actions/save-document-to-reader.md) | create | Saves a document to Readwise Reader. |
| [Search Reader Documents](actions/search-reader-documents.md) | read | Finds documents in Readwise Reader by query. |
| [Update Reader Document](actions/update-reader-document.md) | update | Updates an existing document in Readwise Reader. |

### Reader Document Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Reader Documents](actions/export-reader-documents.md) | read | Starts a Readwise Reader document export. |
| [Get Reader Document Export Status](actions/get-reader-document-export-status.md) | read | Retrieves a Readwise Reader export status. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Review](actions/get-daily-review.md) | read | Retrieves the daily review from Readwise. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Book Tags](actions/list-book-tags.md) | read | Retrieves tags for a Readwise book. |
| [List Highlight Tags](actions/list-highlight-tags.md) | read | Retrieves tags for a Readwise highlight. |
| [List Reader Tags](actions/list-reader-tags.md) | read | Retrieves tags from the Readwise Reader library. |

