# <img src="https://images.mindcloud.co/apps/icons/scribe_1774978435362.png" alt="3Scribe logo" width="28" height="28"> 3Scribe: Universal API

3Scribe transcribes media files and manages transcription jobs through the 3Scribe Developer API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/scribe/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://3scri.be
- **Vendor API docs:** https://helpcentre.3scri.be/developers/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Transcription Jobs](actions/list-transcription-jobs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scribe/actions/list-transcription-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (5)

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcription Job Via Pre-Signed URL](actions/create-transcription-job-via-pre-signed-url.md) | create | Creates a new transcription job in 3Scribe from a pre-signed upload URL. |
| [Create Transcription Job Via Public URL](actions/create-transcription-job-via-public-url.md) | create | Creates a new transcription job in 3Scribe from a public URL. |
| [Delete Transcription Job](actions/delete-transcription-job.md) | delete | Deletes an existing transcription job from 3Scribe. |
| [Get Transcription Job](actions/get-transcription-job.md) | read | Retrieves a transcription job from 3Scribe. |
| [List Transcription Jobs](actions/list-transcription-jobs.md) | read | Retrieves transcription jobs from your 3Scribe account. |

