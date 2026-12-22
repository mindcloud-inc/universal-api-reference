# <img src="https://images.mindcloud.co/apps/icons/fresh-air-podcast_1776453103678.png" alt="Fresh Air Podcast logo" width="28" height="28"> Fresh Air Podcast: Universal API

Official NPR Fresh Air podcast RSS feed. Use it to read the latest published episodes and feed metadata from the canonical public NPR feed.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/freshAirPodcast/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.npr.org/podcasts/381444908/fresh-air
- **Vendor API docs:** https://www.npr.org/podcasts/381444908/fresh-air

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Episodes](actions/list-episodes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freshAirPodcast/actions/list-episodes/run" \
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
| [List Episodes](actions/list-episodes.md) | read |  |

