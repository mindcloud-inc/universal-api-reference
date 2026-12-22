# <img src="https://images.mindcloud.co/apps/icons/hippo-video_1775568699673.png" alt="Hippo Video logo" width="28" height="28"> Hippo Video: Universal API

Create, personalize, share, and track videos

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hippoVideo/latest
- **Category:** Marketing
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hippovideo.io
- **Vendor API docs:** https://help.hippovideo.io/support/solutions/folders/19000163093

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Video Categories](actions/list-video-categories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hippoVideo/actions/list-video-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Personalized Video

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Personalized Videos](actions/generate-personalized-videos.md) | create | Creates personalized videos in Hippo Video. |

### Personalized Video Tracking Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Bulk Personalized Video Tracking IDs](actions/generate-bulk-personalized-video-tracking-ids.md) | create | Creates bulk personalized video tracking IDs in Hippo Video. |

### Transcoded Video

| Action | Operation | Description |
| --- | --- | --- |
| [Get Transcoded Video Download URL](actions/get-transcoded-video-download-url.md) | read | Retrieves a download URL for a transcoded Hippo Video archive. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Details](actions/get-video-details.md) | read | Retrieves details for a Hippo Video video. |
| [Import Video](actions/import-video.md) | create | Imports a video into Hippo Video from a downloadable URL. |
| [List Videos](actions/list-videos.md) | read | Retrieves videos from the Hippo Video library. |

### Video Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Video Categories](actions/list-video-categories.md) | read | Retrieves video categories from Hippo Video. |

### Video Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video Reports](actions/get-video-reports.md) | read | Retrieves reports for a Hippo Video video. |

### Video Ticket

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Video Ticket Guest URL](actions/generate-video-ticket-guest-url.md) | read | Retrieves a guest URL for Hippo Video ticket recording. |

### Viewer Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Viewer Profile by Lead Email](actions/get-viewer-profile-by-lead-email.md) | read | Retrieves viewer profiles in Hippo Video by lead email. |
| [Get Viewer Profile by Video](actions/get-viewer-profile-by-video.md) | read | Retrieves viewer profiles for a Hippo Video video. |

