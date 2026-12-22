# <img src="https://images.mindcloud.co/apps/icons/soniox-icon_1775768069191.png" alt="Soniox logo" width="28" height="28"> Soniox: Universal API

Transcribe audio, manage files, and retrieve transcripts

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/soniox/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://soniox.com
- **Vendor API docs:** https://soniox.com/docs/stt/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get models](actions/get-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/soniox/actions/get-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete file](actions/delete-file.md) | delete | Deletes an existing file from Soniox. |
| [Get file](actions/get-file.md) | read | Retrieves a file from Soniox. |
| [Get files](actions/get-files.md) | read | Retrieves uploaded files from Soniox. |

### Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Create transcription](actions/create-transcription.md) | create | Creates a new transcription in Soniox. |
| [Delete transcription](actions/delete-transcription.md) | delete | Deletes an existing transcription from Soniox. |
| [Get transcription](actions/get-transcription.md) | read | Retrieves a transcription from Soniox. |
| [Get transcription transcript](actions/get-transcription-transcript.md) | read | Retrieves transcript text for a Soniox transcription. |
| [Get transcriptions](actions/get-transcriptions.md) | read | Retrieves transcriptions from Soniox. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Get models](actions/get-models.md) | read | Retrieves available transcription models from Soniox. |

