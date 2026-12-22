# <img src="https://images.mindcloud.co/apps/icons/ainoflow-convert_1775768300753.png" alt="Ainoflow Convert logo" width="28" height="28"> Ainoflow Convert: Universal API

Ainoflow Convert API wrapper for document processing, OCR, and audio transcription.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ainoflowConvert/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ainoflow.io/
- **Vendor API docs:** https://www.ainoflow.io/docs/api/convert

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Job Status](actions/get-job-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ainoflowConvert/actions/get-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "00000000-0000-0000-0000-000000000000"
  }
}'
```

## Actions (4)

### Conversion Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Status](actions/get-job-status.md) | read | Retrieves conversion job status and download URLs from Ainoflow Convert. |

### Conversion Submission

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Base64 Document](actions/submit-base64-document.md) | create | Creates a conversion job in Ainoflow Convert from base64 content. |
| [Submit External URL](actions/submit-external-url.md) | create | Creates a conversion job in Ainoflow Convert from an external URL. |
| [Submit File for Processing](actions/submit-file-for-processing.md) | create | Creates a conversion job in Ainoflow Convert from an uploaded file. |

