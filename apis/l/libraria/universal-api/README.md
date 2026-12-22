# <img src="https://images.mindcloud.co/apps/icons/libraria_1775491728362.png" alt="Libraria logo" width="28" height="28"> Libraria: Universal API

Query libraries, manage documents, and embed AI assistants

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/libraria/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://libraria.ai
- **Vendor API docs:** https://docs.libraria.ai/api-reference/home

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Document](actions/get-document.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/libraria/actions/get-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "libraryId": "string",
    "documentId": "string"
  }
}'
```

## Actions (5)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Add Document](actions/add-document.md) | create | Add a new document to your library via scraping or raw text. |
| [Delete Document](actions/delete-document.md) | delete | Delete a document from a library. |
| [Get Document](actions/get-document.md) | read | Get a document from a library. |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Create Query](actions/create-query.md) | create | Make queries to a specific chatbot or library. |
| [Create Query (Legacy)](actions/create-query-legacy.md) | create | Given a query and an optional conversation ID, get a response from your library. |

