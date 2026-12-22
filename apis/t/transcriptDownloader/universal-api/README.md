# <img src="https://images.mindcloud.co/apps/icons/images-5_1774375260302.png" alt="Transcript Downloader logo" width="28" height="28"> Transcript Downloader: Universal API

Extract transcripts, audio, and profile metadata from YouTube and Instagram

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/transcriptDownloader/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://transcriptdownloader.com
- **Vendor API docs:** https://documentation.transcriptdownloader.com/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get YouTube Channel Profile](actions/get-you-tube-channel-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/transcriptDownloader/actions/get-you-tube-channel-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

## Actions (11)

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Get YouTube Channel Profile](actions/get-you-tube-channel-profile.md) | read | Retrieves a YouTube channel profile from Transcript Downloader. |

### Download

| Action | Operation | Description |
| --- | --- | --- |
| [Get Download](actions/get-download.md) | read | Retrieves a download from Transcript Downloader. |
| [Initialize Instagram Audio Download](actions/initialize-instagram-audio-download.md) | create | Creates an Instagram audio download in Transcript Downloader. |
| [Initialize YouTube Audio Download](actions/initialize-you-tube-audio-download.md) | create | Creates a YouTube audio download in Transcript Downloader. |

### Instagram Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instagram Content](actions/get-instagram-content.md) | read | Retrieves Instagram content metadata from Transcript Downloader. |
| [List Instagram Posts and Reels](actions/list-instagram-posts-and-reels.md) | read | Retrieves Instagram posts and reels from Transcript Downloader. |

### Instagram Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Instagram Profile](actions/get-instagram-profile.md) | read | Retrieves an Instagram profile from Transcript Downloader. |

### Speaker Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transcript with Speaker Labels](actions/create-transcript-with-speaker-labels.md) | create | Creates a transcript with speaker labels in Transcript Downloader. |

### Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Create YouTube Transcript](actions/create-you-tube-transcript.md) | create | Creates a YouTube transcript in Transcript Downloader. |
| [Get YouTube Transcript](actions/get-you-tube-transcript.md) | read | Retrieves a YouTube transcript from Transcript Downloader. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Test Webhook URL](actions/test-webhook-url.md) | create | Tests a webhook URL in Transcript Downloader. |

