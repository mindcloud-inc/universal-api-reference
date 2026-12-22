# <img src="https://images.mindcloud.co/apps/icons/quanta-science-podcast_1776431408232.png" alt="Quanta Science Podcast logo" width="28" height="28"> Quanta Science Podcast: Universal API

Browse Quanta podcast episodes and audio links

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quantaSciencePodcast/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.quantamagazine.org
- **Vendor API docs:** https://www.quantamagazine.org/tag/quanta-podcast/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Podcast Episodes](actions/list-podcast-episodes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantaSciencePodcast/actions/list-podcast-episodes/run" \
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
| [List Podcast Episodes](actions/list-podcast-episodes.md) | read |  |

