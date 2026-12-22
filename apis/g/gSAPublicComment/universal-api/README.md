# GSA Public Comment: Universal API

Query federal regulatory dockets, documents, and public comments from Regulations.gov.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gSAPublicComment/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.regulations.gov
- **Vendor API docs:** https://open.gsa.gov/api/regulationsgov/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agency Categories](actions/list-agency-categories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSAPublicComment/actions/list-agency-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "acronym": "string"
  }
}'
```

## Actions (7)

### Agency Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Agency Categories](actions/list-agency-categories.md) | read | Retrieves agency categories for an acronym from GSA Public Comment. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Comment](actions/get-comment.md) | read | Retrieves a specific comment from GSA Public Comment. |
| [List Comments](actions/list-comments.md) | read | Retrieves a list of comments from GSA Public Comment. |

### Docket

| Action | Operation | Description |
| --- | --- | --- |
| [Get Docket](actions/get-docket.md) | read | Retrieves a specific docket from GSA Public Comment. |
| [List Dockets](actions/list-dockets.md) | read | Retrieves a list of dockets from GSA Public Comment. |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Get Document](actions/get-document.md) | read | Retrieves a specific document from GSA Public Comment. |
| [List Documents](actions/list-documents.md) | read | Retrieves a list of documents from GSA Public Comment. |

