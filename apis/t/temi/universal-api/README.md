# <img src="https://images.mindcloud.co/apps/icons/favicon-www-temi-com-48x48_1777047281053.png" alt="Temi logo" width="28" height="28"> Temi: Universal API

Transcribe audio and video with Temi, list transcription jobs, retrieve transcripts, share editor links, and manage account details.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/temi/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.temi.com/api
- **Vendor API docs:** https://www.temi.com/api/reference/v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/temi/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves Temi account details. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Job](actions/create-job.md) | create | Creates a transcription job in Temi. |
| [Delete Job](actions/delete-job.md) | delete | Deletes a transcription job from Temi. |
| [List Jobs](actions/list-jobs.md) | read | Retrieves transcription jobs from Temi. |

### Transcript Share Link

| Action | Operation | Description |
| --- | --- | --- |
| [Share Transcript Editor URL](actions/share-transcript-editor-url.md) | create | Creates a shareable transcript editor URL in Temi. |

