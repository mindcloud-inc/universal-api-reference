# <img src="https://images.mindcloud.co/apps/icons/mindee_1774273276873.png" alt="Mindee logo" width="28" height="28"> Mindee: Universal API

Extract document data, classify files, crop pages, and run OCR

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mindee/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mindee.com
- **Vendor API docs:** https://docs.mindee.com/integrations/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Job Status](actions/get-job-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindee/actions/get-job-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string"
  }
}'
```

## Actions (11)

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Job Status](actions/get-job-status.md) | read | Retrieves a job status from Mindee. |
| [Start Classification Job From URL](actions/start-classification-job-from-url.md) | create | Creates a new classification job in Mindee from a URL. |
| [Start Crop Job From URL](actions/start-crop-job-from-url.md) | create | Creates a new crop job in Mindee from a URL. |
| [Start Extraction Job From URL](actions/start-extraction-job-from-url.md) | create | Creates a new extraction job in Mindee from a URL. |
| [Start OCR Job From URL](actions/start-ocr-job-from-url.md) | create | Creates a new OCR job in Mindee from a URL. |
| [Start Split Job From URL](actions/start-split-job-from-url.md) | create | Creates a new split job in Mindee from a URL. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Classification Result](actions/get-classification-result.md) | read | Retrieves a classification result from Mindee. |
| [Get Crop Result](actions/get-crop-result.md) | read | Retrieves a crop result from Mindee. |
| [Get Extraction Result](actions/get-extraction-result.md) | read | Retrieves an extraction result from Mindee. |
| [Get OCR Result](actions/get-ocr-result.md) | read | Retrieves an OCR result from Mindee. |
| [Get Split Result](actions/get-split-result.md) | read | Retrieves a split result from Mindee. |

