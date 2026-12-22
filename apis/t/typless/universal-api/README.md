# <img src="https://images.mindcloud.co/apps/icons/typless_1776175695005.png" alt="Typless logo" width="28" height="28"> Typless: Universal API

Typless is an AI-powered document extraction platform for automating manual data entry from invoices and other documents. This app wraps the official Typless API for accounts payable workflows, document training, extraction, asynchronous polling, and pretrained-model extraction.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/typless/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://typless.com/
- **Vendor API docs:** https://typless.gitbook.io/typlessapi/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Awaiting Poll Extractions](actions/list-awaiting-poll-extractions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typless/actions/list-awaiting-poll-extractions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Add Document](actions/add-document.md) | create |  |
| [Add Document Async](actions/add-document-async.md) | create |  |
| [Add Document Feedback](actions/add-document-feedback.md) | create |  |
| [Extract Data](actions/extract-data.md) | create |  |
| [Extract Data Async](actions/extract-data-async.md) | create |  |
| [Extract Pretrained Model Data](actions/extract-pretrained-model-data.md) | create |  |
| [Get Extraction Data](actions/get-extraction-data.md) | read |  |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [List Awaiting Poll Extractions](actions/list-awaiting-poll-extractions.md) | read |  |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Start Training](actions/start-training.md) | create |  |

