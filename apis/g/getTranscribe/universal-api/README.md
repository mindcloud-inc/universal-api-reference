# <img src="https://images.mindcloud.co/apps/icons/gettranscribe-icon_1775827732256.png" alt="GetTranscribe logo" width="28" height="28"> GetTranscribe: Universal API

GetTranscribe API wrapper for managing video transcriptions, folders, and user account data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/getTranscribe/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.gettranscribe.ai
- **Vendor API docs:** https://www.gettranscribe.ai/api-documentation/authentication

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Folders](actions/list-folders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/getTranscribe/actions/list-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Folder

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a folder in GetTranscribe. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from GetTranscribe. |
| [Update Folder](actions/update-folder.md) | update | Updates a folder in GetTranscribe. |

### Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcription](actions/create-transcription.md) | create | Creates a transcription in GetTranscribe from a video URL. |
| [Get Transcription](actions/get-transcription.md) | read | Retrieves a transcription from GetTranscribe by ID. |
| [List Transcriptions](actions/list-transcriptions.md) | read | Retrieves transcriptions from GetTranscribe by filters. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read | Retrieves user account details from GetTranscribe. |

