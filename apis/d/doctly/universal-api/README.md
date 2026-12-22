# <img src="https://images.mindcloud.co/apps/icons/doctly_1775499585662.png" alt="Doctly logo" width="28" height="28"> Doctly: Universal API

Convert documents to Markdown and extract structured data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/doctly/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://doctly.ai
- **Vendor API docs:** https://docs.doctly.ai/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Extractors](actions/list-extractors.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/doctly/actions/list-extractors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (9)

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Document](actions/delete-document.md) | delete |  |
| [Get Document](actions/get-document.md) | read |  |
| [List Documents](actions/list-documents.md) | read |  |
| [Process Document](actions/process-document.md) | create |  |
| [Run Extractor](actions/run-extractor.md) | create |  |

### Extractor

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Extractor](actions/delete-extractor.md) | delete |  |
| [Get Extractor](actions/get-extractor.md) | read |  |
| [List Extractors](actions/list-extractors.md) | read |  |
| [Update Extractor](actions/update-extractor.md) | update |  |

