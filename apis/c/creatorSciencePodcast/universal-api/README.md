# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-17-as-10_1776432100597.png" alt="Creator Science Podcast logo" width="28" height="28"> Creator Science Podcast: Universal API

List Creator Science podcast episodes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/creatorSciencePodcast/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://podcast.creatorscience.com
- **Vendor API docs:** https://podcast.creatorscience.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Podcast Episodes](actions/list-podcast-episodes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/creatorSciencePodcast/actions/list-podcast-episodes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Podcast Episode

| Action | Operation | Description |
| --- | --- | --- |
| [List Podcast Episodes](actions/list-podcast-episodes.md) | read | Retrieves podcast episodes from the Creator Science Podcast feed. |

