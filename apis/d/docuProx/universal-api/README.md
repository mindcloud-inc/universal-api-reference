# <img src="https://images.mindcloud.co/apps/icons/docu-prox_1774899881444.png" alt="DocuProx logo" width="28" height="28"> DocuProx: Universal API

Extract document data, submit jobs, and retrieve results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docuProx/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://docuprox.com
- **Vendor API docs:** https://docuprox.com/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Job Status](actions/get-job-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuProx/actions/get-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

## Actions (6)

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Process Document](actions/process-document.md) | create |  |
| [Process Document Binary Upload](actions/process-document-binary-upload.md) | create |  |
| [Process Document with Agent](actions/process-document-with-agent.md) | create |  |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Processing Job](actions/create-processing-job.md) | create |  |
| [Get Job Status](actions/get-job-status.md) | read |  |
| [Retrieve Job Results](actions/retrieve-job-results.md) | read |  |

