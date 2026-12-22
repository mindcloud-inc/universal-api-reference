# <img src="https://images.mindcloud.co/apps/icons/darknet_1776442906989.jpeg" alt="Darknet Diaries Podcast logo" width="28" height="28"> Darknet Diaries Podcast: Universal API

Browse Darknet Diaries episodes and podcast metadata

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/darknetDiariesPodcast/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://darknetdiaries.com
- **Vendor API docs:** https://darknetdiaries.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Episode By GUID](actions/get-episode-by-guid.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/darknetDiariesPodcast/actions/get-episode-by-guid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guid": "prx_7057_cb64ead7-d1f0-41c4-885c-84ce8b3e42d9"
  }
}'
```

## Actions (20)

### Episode

| Action | Operation | Description |
| --- | --- | --- |
| [Get Episode By GUID](actions/get-episode-by-guid.md) | read | Retrieves a podcast episode by GUID from Darknet Diaries Podcast. |
| [Get Episode By Number](actions/get-episode-by-number.md) | read | Retrieves a podcast episode by episode number from Darknet Diaries Podcast. |
| [Get Latest Episode](actions/get-latest-episode.md) | read | Retrieves the latest podcast episode from Darknet Diaries Podcast. |
| [List Clean Episodes](actions/list-clean-episodes.md) | read | Retrieves clean podcast episodes from Darknet Diaries Podcast. |
| [List Episodes](actions/list-episodes.md) | read | Retrieves podcast episodes from Darknet Diaries Podcast. |
| [List Episodes By Date Range](actions/list-episodes-by-date-range.md) | read | Retrieves podcast episodes in a date range from Darknet Diaries Podcast. |
| [List Episodes Published After](actions/list-episodes-published-after.md) | read | Retrieves podcast episodes published after a date from Darknet Diaries Podcast. |
| [List Episodes Published Before](actions/list-episodes-published-before.md) | read | Retrieves podcast episodes published before a date from Darknet Diaries Podcast. |
| [List Episodes With Transcripts](actions/list-episodes-with-transcripts.md) | read | Retrieves podcast episodes with transcripts from Darknet Diaries Podcast. |
| [List Episodes Without Transcripts](actions/list-episodes-without-transcripts.md) | read | Retrieves podcast episodes without transcripts from Darknet Diaries Podcast. |
| [List Explicit Episodes](actions/list-explicit-episodes.md) | read | Retrieves explicit podcast episodes from Darknet Diaries Podcast. |
| [List Recent Episodes](actions/list-recent-episodes.md) | read | Retrieves recent podcast episodes from Darknet Diaries Podcast. |
| [Search Episodes By Summary](actions/search-episodes-by-summary.md) | read | Finds podcast episodes in Darknet Diaries Podcast by summary text. |
| [Search Episodes By Title](actions/search-episodes-by-title.md) | read | Finds podcast episodes in Darknet Diaries Podcast by title. |

### Episode Artwork

| Action | Operation | Description |
| --- | --- | --- |
| [List Episode Artwork](actions/list-episode-artwork.md) | read | Retrieves episode artwork from Darknet Diaries Podcast. |

### Episode Audio Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Episode Audio Assets](actions/list-episode-audio-assets.md) | read | Retrieves episode audio assets from Darknet Diaries Podcast. |

### Episode Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [List Episode Transcripts](actions/list-episode-transcripts.md) | read | Retrieves episode transcripts from Darknet Diaries Podcast. |

### Podcast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast Metadata](actions/get-podcast-metadata.md) | read | Retrieves podcast metadata from Darknet Diaries Podcast. |

### Podcast Artwork

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast Artwork](actions/get-podcast-artwork.md) | read | Retrieves podcast artwork from Darknet Diaries Podcast. |

### Podcast Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast Feed Information](actions/get-podcast-feed-information.md) | read | Retrieves podcast feed information from Darknet Diaries Podcast. |

