# <img src="https://images.mindcloud.co/apps/icons/video-db_1774470863013.png" alt="VideoDB logo" width="28" height="28"> VideoDB: Universal API

Upload, search, and analyze video, audio, and image content

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/videoDB/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://videodb.io
- **Vendor API docs:** https://docs.videodb.io/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Videos](actions/list-videos.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/videoDB/actions/list-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (11)

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in VideoDB. |
| [Delete Collection](actions/delete-collection.md) | delete | Deletes an existing collection from VideoDB. |
| [Get Collection](actions/get-collection.md) | read | Retrieves a collection from VideoDB. |
| [List Collections](actions/list-collections.md) | read | Retrieves collections from VideoDB. |
| [Update Collection](actions/update-collection.md) | update | Updates an existing collection in VideoDB. |

### Transcription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Transcription](actions/get-video-transcription.md) | read | Retrieves a video transcription from VideoDB. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Video](actions/delete-video.md) | delete | Deletes an existing video from VideoDB. |
| [Get Video Details](actions/get-video-details.md) | read | Retrieves video details from VideoDB. |
| [List Videos](actions/list-videos.md) | read | Retrieves videos from VideoDB. |
| [Update Video](actions/update-video.md) | update | Updates an existing video in VideoDB. |
| [Upload to Collection](actions/upload-to-collection.md) | create | Uploads media to a collection in VideoDB. |

