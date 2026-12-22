# <img src="https://images.mindcloud.co/apps/icons/proofy_1776187692979.png" alt="Proofy logo" width="28" height="28"> Proofy: Universal API

Verify emails in real time and process batch or file checks

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/proofy/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://proofy.io/
- **Vendor API docs:** https://docs.proofy.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Batch Status](actions/check-batch-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proofy/actions/check-batch-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (11)

### Batch Request

| Action | Operation | Description |
| --- | --- | --- |
| [Check Batch Status](actions/check-batch-status.md) | read |  |
| [Create Batch Request](actions/create-batch-request.md) | create |  |
| [Delete Batch Request](actions/delete-batch-request.md) | delete |  |

### Batch Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Batch Results](actions/get-batch-results.md) | read |  |

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Available Credits](actions/get-available-credits.md) | read |  |

### Email Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Single Email](actions/verify-single-email.md) | read |  |

### File Request

| Action | Operation | Description |
| --- | --- | --- |
| [Check File Status](actions/check-file-status.md) | read |  |
| [Delete File](actions/delete-file.md) | delete |  |
| [Upload File](actions/upload-file.md) | create |  |
| [Upload File by URL](actions/upload-file-by-url.md) | create |  |

### File Result

| Action | Operation | Description |
| --- | --- | --- |
| [Download File Results](actions/download-file-results.md) | read |  |

