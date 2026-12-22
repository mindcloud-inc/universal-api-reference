# <img src="https://images.mindcloud.co/apps/icons/all-things-considered-podcast_1777563326167.png" alt="All Things Considered Podcast logo" width="28" height="28"> All Things Considered Podcast: Universal API

Read All Things Considered stories and audio links

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/allThingsConsideredPodcast/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.npr.org/programs/all-things-considered
- **Vendor API docs:** https://www.npr.org/programs/all-things-considered/archive

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Stories](actions/list-stories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/allThingsConsideredPodcast/actions/list-stories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Archive Show

| Action | Operation | Description |
| --- | --- | --- |
| [List Archive Shows](actions/list-archive-shows.md) | read | Retrieves archived shows from All Things Considered Podcast. |
| [List Archive Shows By Date](actions/list-archive-shows-by-date.md) | read | Retrieves archived shows by date from All Things Considered Podcast. |

### Audio Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Story Audio Metadata](actions/get-story-audio-metadata.md) | read | Retrieves story audio metadata from All Things Considered Podcast. |

### Embedded Player

| Action | Operation | Description |
| --- | --- | --- |
| [Get Embedded Player Metadata](actions/get-embedded-player-metadata.md) | read | Retrieves embedded player metadata from All Things Considered Podcast. |

### Feed Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Feed Metadata](actions/get-feed-metadata.md) | read | Retrieves feed metadata from All Things Considered Podcast. |

### Story

| Action | Operation | Description |
| --- | --- | --- |
| [Get Story Details](actions/get-story-details.md) | read | Retrieves story details from All Things Considered Podcast. |
| [List Stories](actions/list-stories.md) | read | Retrieves recent stories from All Things Considered Podcast. |

### Transcript

| Action | Operation | Description |
| --- | --- | --- |
| [Get Story Transcript](actions/get-story-transcript.md) | read | Retrieves a story transcript from All Things Considered Podcast. |

