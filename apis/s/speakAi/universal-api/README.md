# <img src="https://images.mindcloud.co/apps/icons/speak-ai_1773958307887.png" alt="Speak Ai logo" width="28" height="28"> Speak Ai: Universal API

Upload audio, video, or text to Speak Ai, retrieve transcripts and insights, manage folders and recorders, and export analyzed content.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/speakAi/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://speakai.co/
- **Vendor API docs:** https://docs.speakai.co/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Request Access Token](actions/request-access-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/request-access-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Export Jobs

| Action | Operation | Description |
| --- | --- | --- |
| [Export Content](actions/export-content.md) | create | Creates a content export in Speak Ai. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Media](actions/delete-media.md) | delete | Deletes an existing media item from Speak Ai. |
| [Get Media Insight](actions/get-media-insight.md) | read | Retrieves media insights from Speak Ai. |
| [Get Media Status](actions/get-media-status.md) | read | Retrieves media status details from Speak Ai. |
| [Get Media Transcript](actions/get-media-transcript.md) | read | Retrieves a media transcript from Speak Ai. |
| [Get Upload Signed URL](actions/get-upload-signed-url.md) | read | Retrieves an upload signed URL from Speak Ai. |
| [List Media](actions/list-media.md) | read | Retrieves media from Speak Ai. |
| [Update Media](actions/update-media.md) | update | Updates an existing media item in Speak Ai. |
| [Update Media Speakers](actions/update-media-speakers.md) | update | Updates transcript speaker names in Speak Ai. |
| [Upload Media](actions/upload-media.md) | create | Creates a media file in Speak Ai. |

### Folders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Folder](actions/create-folder.md) | create | Creates a folder in Speak Ai. |
| [Delete Folder](actions/delete-folder.md) | delete | Deletes an existing folder from Speak Ai. |
| [Get Folder](actions/get-folder.md) | read | Retrieves folder details from Speak Ai. |
| [List Folders](actions/list-folders.md) | read | Retrieves folders from Speak Ai. |
| [Update Folder](actions/update-folder.md) | update | Updates an existing folder in Speak Ai. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Text Note](actions/create-text-note.md) | create | Creates a text note in Speak Ai. |
| [Delete Text Note](actions/delete-text-note.md) | delete | Deletes an existing text note from Speak Ai. |
| [Get Text Insight](actions/get-text-insight.md) | read | Retrieves text insights from Speak Ai. |
| [Reanalyze Text](actions/reanalyze-text.md) | update |  |
| [Update Text Note](actions/update-text-note.md) | update | Updates an existing text note in Speak Ai. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Create Recorder](actions/create-recorder.md) | create | Creates a recorder in Speak Ai. |
| [Get Recorder](actions/get-recorder.md) | read | Retrieves recorder details from Speak Ai. |
| [List Recorders](actions/list-recorders.md) | read | Retrieves recorders from Speak Ai. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Request Access Token](actions/request-access-token.md) | read | Requests an access token from Speak Ai. |

