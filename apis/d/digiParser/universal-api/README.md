# <img src="https://images.mindcloud.co/apps/icons/digiparser_1774649626416.png" alt="DigiParser logo" width="28" height="28"> DigiParser: Universal API

Extract structured data from invoices, receipts, forms, and other documents with DigiParser OCR and parser workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/digiParser/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.digiparser.com
- **Vendor API docs:** https://www.digiparser.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Parsers](actions/list-parsers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digiParser/actions/list-parsers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Documents](actions/delete-documents.md) | delete |  |
| [Get Document Data](actions/get-document-data.md) | read |  |
| [Reprocess Document](actions/reprocess-document.md) | update |  |
| [Upload via URL](actions/upload-via-url.md) | create |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Parsers](actions/list-parsers.md) | read |  |

