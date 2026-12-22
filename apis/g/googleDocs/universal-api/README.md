# <img src="https://images.mindcloud.co/apps/icons/google-docs-default_1779718939326.png" alt="Google Docs logo" width="28" height="28"> Google Docs: Universal API

Create documents, collaborate in real time, review feedback, and refine content.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleDocs/latest
- **Category:** Content & Files / Storage
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://docs.google.com
- **Vendor API docs:** https://developers.google.com/workspace/docs/api/reference/rest

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Documents](actions/list-documents.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDocs/actions/list-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Blank Document](actions/create-blank-document.md) | create | Creates a new blank document in Google Docs. |
| [Delete Document](actions/delete-document.md) | delete | Permanently deletes a Google Docs document from Google Drive. |
| [Get Document](actions/get-document.md) | read | Retrieves a Google Docs document by ID. |
| [Insert Text](actions/insert-text.md) | update | Inserts text into a Google Docs document. |
| [List Documents](actions/list-documents.md) | read | Finds Google Docs and Word documents in Google Drive. |
| [Replace All Text](actions/replace-all-text.md) | update | Replaces matching text in a Google Docs document. |

