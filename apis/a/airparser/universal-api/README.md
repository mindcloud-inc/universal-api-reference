# <img src="https://images.mindcloud.co/apps/icons/airparser_1773782077325.png" alt="Airparser logo" width="28" height="28"> Airparser: Universal API

Parse documents, extract structured data, and manage inbox schemas

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/airparser/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://airparser.com
- **Vendor API docs:** https://help.airparser.com/public-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Inboxes](actions/list-inboxes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airparser/actions/list-inboxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Extended Document Details](actions/get-extended-document-details.md) | read | Retrieves extended document details from Airparser. |
| [List Documents](actions/list-documents.md) | read | Retrieves documents from an Airparser inbox. |
| [Parse Document Async](actions/parse-document-async.md) | create | Parses a document asynchronously in Airparser. |
| [Parse Document Sync](actions/parse-document-sync.md) | create | Parses a document synchronously in Airparser. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Extraction Schema](actions/clone-extraction-schema.md) | create | Clones an extraction schema between Airparser inboxes. |
| [Create Or Update Extraction Schema](actions/create-or-update-extraction-schema.md) | update | Creates or updates an extraction schema in Airparser. |
| [Delete Inbox](actions/delete-inbox.md) | delete | Deletes an existing inbox from Airparser. |
| [List Inboxes](actions/list-inboxes.md) | read | Retrieves all inbox records from Airparser. |

