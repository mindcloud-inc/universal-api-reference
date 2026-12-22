# <img src="https://images.mindcloud.co/apps/icons/video-indexer_1777994090564.png" alt="Video Indexer (V2) logo" width="28" height="28"> Video Indexer (V2): Universal API

Upload, index, search, and retrieve video insights

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/videoIndexerV2/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vi.microsoft.com
- **Vendor API docs:** https://learn.microsoft.com/en-us/connectors/videoindexer-v2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Accounts](actions/get-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/videoIndexerV2/actions/get-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Access Token](actions/get-account-access-token.md) | read | Retrieves an account access token from Video Indexer (V2). |

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read | Retrieves an account from Video Indexer (V2). |
| [Get Accounts](actions/get-accounts.md) | read | Retrieves accounts from Video Indexer (V2). |

### Face

| Action | Operation | Description |
| --- | --- | --- |
| [Update Face Name](actions/update-face-name.md) | update | Updates a face name in Video Indexer (V2). |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Video](actions/delete-video.md) | delete | Deletes a video from Video Indexer (V2). |
| [List Videos](actions/list-videos.md) | read | Retrieves videos from Video Indexer (V2). |
| [Re-Index Video](actions/re-index-video.md) | update | Re-indexes a video in Video Indexer (V2). |
| [Search Videos](actions/search-videos.md) | read | Finds videos in Video Indexer (V2) by query. |
| [Upload Video And Index](actions/upload-video-and-index.md) | create | Uploads and indexes a video in Video Indexer (V2). |

### Video Captions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Captions](actions/get-video-captions.md) | read | Retrieves video captions from Video Indexer (V2). |

### Video Id

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video ID By External ID](actions/get-video-id-by-external-id.md) | read | Retrieves a video ID from an external ID in Video Indexer (V2). |

### Video Index

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Index](actions/get-video-index.md) | read | Retrieves a video's index from Video Indexer (V2). |

### Video Source File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Video Source File](actions/delete-video-source-file.md) | delete | Deletes a video's source file from Video Indexer (V2). |

### Video Thumbnail

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Thumbnail](actions/get-video-thumbnail.md) | read | Retrieves a video thumbnail from Video Indexer (V2). |

### Video Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Update Video Transcript](actions/update-video-transcript.md) | update | Updates a video's transcript in Video Indexer (V2). |

