# <img src="https://images.mindcloud.co/apps/icons/freakonomics-radio-podcast_1776694311541.png" alt="Freakonomics Radio Podcast logo" width="28" height="28"> Freakonomics Radio Podcast: Universal API

Read public episode and show metadata from the official Freakonomics Radio RSS feed.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/freakonomicsRadioPodcast/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://freakonomics.com
- **Vendor API docs:** https://feeds.simplecast.com/Y8lFbOT4

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Episodes](actions/list-episodes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freakonomicsRadioPodcast/actions/list-episodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Episode

| Action | Operation | Description |
| --- | --- | --- |
| [List Episodes](actions/list-episodes.md) | read | Retrieves episodes from the Freakonomics Radio RSS feed. |

