# <img src="https://images.mindcloud.co/apps/icons/66d1739eb3d771283bb9e675-favicon_1774534973997.png" alt="Gladia logo" width="28" height="28"> Gladia: Universal API

Gladia: Transcribe audio, stream speech, and extract voice insights

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gladia/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.gladia.io
- **Vendor API docs:** https://docs.gladia.io/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Pre-recorded Transcriptions](actions/list-pre-recorded-transcriptions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gladia/actions/list-pre-recorded-transcriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Audio File

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Audio File](actions/upload-audio-file.md) | create | Uploads an audio file to Gladia. |

### Job History Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Job History](actions/list-job-history.md) | read | Retrieves historical job records from Gladia. |

### Legacy Audio Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Legacy Audio Transcription](actions/create-legacy-audio-transcription.md) | create | Creates a legacy audio transcription job in Gladia. |

### Legacy Video Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Legacy Video Transcription](actions/create-legacy-video-transcription.md) | create | Creates a legacy video transcription job in Gladia. |

### Live Audio File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Live Audio File](actions/download-live-audio-file.md) | read | Retrieves a live transcription recording from Gladia. |

### Live Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Live Job](actions/create-live-job.md) | create | Creates a live transcription job in Gladia. |
| [Delete Live Job](actions/delete-live-job.md) | delete | Deletes a live job from Gladia. |
| [Get Live Job](actions/get-live-job.md) | read | Retrieves a live job's status, parameters, and result from Gladia. |
| [List Live Jobs](actions/list-live-jobs.md) | read | Retrieves live jobs from Gladia. |
| [Update Live Job Debug Params](actions/update-live-job-debug-params.md) | update | Updates live job debug parameters in Gladia. |

### Pre-recorded Audio File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Pre-recorded Audio File](actions/download-pre-recorded-audio-file.md) | read | Retrieves a pre-recorded audio file from Gladia. |

### Pre-recorded Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pre-recorded Transcription](actions/create-pre-recorded-transcription.md) | create | Creates a pre-recorded transcription job in Gladia. |
| [Delete Pre-recorded Transcription](actions/delete-pre-recorded-transcription.md) | delete | Deletes a pre-recorded transcription job from Gladia. |
| [Get Pre-recorded Transcription](actions/get-pre-recorded-transcription.md) | read | Retrieves a pre-recorded job's status, parameters, and result from Gladia. |
| [List Pre-recorded Transcriptions](actions/list-pre-recorded-transcriptions.md) | read | Retrieves pre-recorded transcription jobs from Gladia. |

### Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcription](actions/create-transcription.md) | create | Creates a transcription job in Gladia. |
| [Delete Transcription](actions/delete-transcription.md) | delete | Deletes a transcription job from Gladia. |
| [Get Transcription](actions/get-transcription.md) | read | Retrieves a transcription job's status, parameters, and result from Gladia. |
| [List Transcriptions](actions/list-transcriptions.md) | read | Retrieves transcription jobs from the Gladia API. |

### Transcription Audio File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Transcription Audio File](actions/download-transcription-audio-file.md) | read | Retrieves a transcription audio file from Gladia. |

