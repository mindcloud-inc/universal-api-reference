# <img src="https://images.mindcloud.co/apps/icons/code-switch-tile-npr-network-01-sq-d238b5cbd3882f82ea3253c4facbe1f6fc9a78a1_1776451870057.jpeg" alt="Code Switch Podcast logo" width="28" height="28"> Code Switch Podcast: Universal API

Official NPR Code Switch podcast RSS feed.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/codeSwitchPodcast/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.npr.org/podcasts/510312/codeswitch
- **Vendor API docs:** https://www.npr.org/podcasts/510312/codeswitch

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Podcast Feed](actions/get-podcast-feed.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeSwitchPodcast/actions/get-podcast-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Podcast Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Podcast Feed](actions/get-podcast-feed.md) | read | Retrieves the Code Switch podcast RSS feed from NPR. |

