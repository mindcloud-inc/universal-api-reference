# <img src="https://images.mindcloud.co/apps/icons/screenshot-2026-05-06-at-14_1778088981091.png" alt="Speech is Cheap logo" width="28" height="28"> Speech is Cheap: Universal API

Speech is Cheap provides low-cost speech-to-text transcription jobs for publicly accessible audio and video files, with optional speaker, word, language, privacy, and webhook controls.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/speechIsCheap/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://speechischeap.com/
- **Vendor API docs:** https://docs.speechischeap.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Health](actions/get-api-health.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/speechIsCheap/actions/get-api-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (4)

### Api Health

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Health](actions/get-api-health.md) | read | Retrieves Speech is Cheap API health status. |

### Transcription Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Transcription Job](actions/cancel-transcription-job.md) | delete | Deletes a pending transcription job from Speech is Cheap. |
| [Create Transcription Job](actions/create-transcription-job.md) | create | Creates a new transcription job in Speech is Cheap. |
| [Get Transcription Job](actions/get-transcription-job.md) | read | Retrieves a transcription job from Speech is Cheap. |

